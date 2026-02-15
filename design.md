# Design Document: AI Travel Planning Service

## Overview

The AI Travel Planning Service is a serverless AWS-based system that generates comprehensive, personalized travel itineraries. The system leverages AWS Lambda for compute, DynamoDB for storage, API Gateway for routing, and integrates with external AI and weather services to provide intelligent, weather-aware travel recommendations within budget constraints.

The architecture follows a microservices pattern with three main Lambda functions handling itinerary generation, weather context, and trip retrieval. The system is designed for high availability, automatic scaling, and cost-effectiveness suitable for production deployment.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    Client[Frontend Client] --> APIG[API Gateway]
    APIG --> LF1[Itinerary Generator Lambda]
    APIG --> LF2[Weather Service Lambda]
    APIG --> LF3[Trip Retrieval Lambda]
    
    LF1 --> DDB[(DynamoDB)]
    LF1 --> LLM[LLM Service<br/>Bedrock/OpenAI]
    LF1 --> Weather[OpenWeatherMap API]
    LF2 --> Weather
    LF3 --> DDB
    
    subgraph "AWS Cloud"
        APIG
        LF1
        LF2
        LF3
        DDB
    end
    
    subgraph "External Services"
        LLM
        Weather
    end
```

### Service Architecture

The system is composed of three main services:

1. **Itinerary Generation Service**: Core AI-powered itinerary creation
2. **Weather Context Service**: Weather data retrieval and analysis
3. **Trip Storage Service**: Persistent storage and retrieval of generated trips

### AWS Infrastructure Components

- **API Gateway**: RESTful API routing with CORS support
- **Lambda Functions**: Serverless compute for business logic
- **DynamoDB**: NoSQL database for trip storage with automatic scaling
- **IAM Roles**: Least-privilege access control for Lambda functions
- **CloudWatch**: Logging and monitoring for all components

## Components and Interfaces

### API Gateway Configuration

**Base URL**: `https://api.{domain}/v1`

**Endpoints**:
- `POST /generate-itinerary` → Itinerary Generator Lambda
- `GET /weather-context` → Weather Service Lambda  
- `GET /trips/{trip_id}` → Trip Retrieval Lambda

**CORS Configuration**:
- Allow Origins: `*` (configurable for production)
- Allow Methods: `GET, POST, OPTIONS`
- Allow Headers: `Content-Type, Authorization`

### Lambda Function Interfaces

#### Itinerary Generator Lambda

**Runtime**: Python 3.11
**Memory**: 1024 MB
**Timeout**: 30 seconds

**Input Schema**:
```json
{
  "destination": "string (required)",
  "start_date": "string (ISO 8601, required)",
  "duration": "integer (1-30, required)",
  "budget": "number (positive, required)",
  "travel_type": "enum [leisure, adventure, cultural, family] (required)"
}
```

**Output Schema**:
```json
{
  "trip_id": "string (UUID)",
  "destination": "string",
  "start_date": "string",
  "duration": "integer",
  "budget": "number",
  "travel_type": "string",
  "total_cost": "number",
  "daily_itinerary": [
    {
      "day": "integer",
      "date": "string (ISO 8601)",
      "activities": [
        {
          "time_slot": "string (HH:MM-HH:MM)",
          "activity": "string",
          "location": "string",
          "type": "enum [indoor, outdoor]",
          "weather_suitability": "string",
          "estimated_cost": "number",
          "duration_minutes": "integer"
        }
      ],
      "accommodation": {
        "name": "string",
        "location": "string",
        "cost_per_night": "number",
        "amenities": ["string"]
      },
      "transportation": [
        {
          "from": "string",
          "to": "string",
          "mode": "string",
          "duration_minutes": "integer",
          "cost": "number"
        }
      ],
      "daily_cost": "number"
    }
  ],
  "weather_summary": "string",
  "ui_metadata": {
    "glass_morphism_compatible": "boolean",
    "card_layouts": ["string"],
    "visual_assets": ["string"]
  }
}
```

#### Weather Service Lambda

**Runtime**: Python 3.11
**Memory**: 512 MB
**Timeout**: 10 seconds

**Input Schema**:
```json
{
  "destination": "string (required)",
  "start_date": "string (ISO 8601, required)",
  "end_date": "string (ISO 8601, required)"
}
```

**Output Schema**:
```json
{
  "destination": "string",
  "date_range": {
    "start": "string",
    "end": "string"
  },
  "summary": "string",
  "daily_forecast": [
    {
      "date": "string (ISO 8601)",
      "temperature": {
        "min": "number",
        "max": "number",
        "unit": "string"
      },
      "conditions": "string",
      "precipitation_chance": "number",
      "wind_speed": "number",
      "humidity": "number",
      "indoor_recommended": "boolean"
    }
  ]
}
```

#### Trip Retrieval Lambda

**Runtime**: Python 3.11
**Memory**: 256 MB
**Timeout**: 5 seconds

**Input**: Path parameter `trip_id`

**Output**: Same schema as Itinerary Generator Lambda output

### External Service Interfaces

#### LLM Service Integration

**Primary**: Amazon Bedrock (Claude 3 Haiku)
**Fallback**: OpenAI GPT-3.5-turbo

**Prompt Template**:
```
Generate a detailed travel itinerary for {destination} from {start_date} for {duration} days.
Budget: ${budget}
Travel Type: {travel_type}
Weather Forecast: {weather_data}

Requirements:
- Stay within budget
- Include specific times, locations, and costs
- Consider weather conditions
- Provide indoor alternatives for bad weather
- Include realistic transportation between locations
- Suggest appropriate accommodations

Format the response as structured data with day-by-day breakdown.
```

#### OpenWeatherMap API Integration

**Endpoint**: `https://api.openweathermap.org/data/2.5/forecast`
**Authentication**: API Key
**Rate Limit**: 1000 calls/day (free tier)

**Request Parameters**:
- `q`: City name
- `appid`: API key
- `units`: metric
- `cnt`: Number of forecasts (up to 40)

## Data Models

### Trip Data Model (DynamoDB)

**Table Name**: `travel-trips`
**Partition Key**: `trip_id` (String)
**Attributes**:

```python
{
    "trip_id": "string (UUID)",
    "destination": "string",
    "start_date": "string (ISO 8601)",
    "duration": "number",
    "budget": "number",
    "travel_type": "string",
    "total_cost": "number",
    "daily_itinerary": "list",  # Complex nested structure
    "weather_summary": "string",
    "ui_metadata": "map",
    "created_at": "string (ISO 8601)",
    "updated_at": "string (ISO 8601)",
    "ttl": "number (Unix timestamp)"  # Auto-expire after 30 days
}
```

**DynamoDB Configuration**:
- **Billing Mode**: On-Demand (pay-per-request)
- **TTL**: Enabled on `ttl` attribute (30-day expiration)
- **Encryption**: AWS managed keys
- **Point-in-time Recovery**: Enabled

### Weather Data Model

```python
{
    "location": "string",
    "date": "string (ISO 8601)",
    "temperature_min": "number",
    "temperature_max": "number",
    "conditions": "string",
    "precipitation_chance": "number",
    "wind_speed": "number",
    "humidity": "number",
    "indoor_recommended": "boolean"
}
```

### Activity Data Model

```python
{
    "time_slot": "string (HH:MM-HH:MM)",
    "activity": "string",
    "location": "string",
    "type": "string (indoor|outdoor)",
    "weather_suitability": "string",
    "estimated_cost": "number",
    "duration_minutes": "number",
    "backup_activity": "string (optional)"
}
```

### Transportation Data Model

```python
{
    "from": "string",
    "to": "string",
    "mode": "string (walk|taxi|bus|train|flight)",
    "duration_minutes": "number",
    "cost": "number",
    "booking_info": "string (optional)"
}
```

### Accommodation Data Model

```python
{
    "name": "string",
    "location": "string",
    "cost_per_night": "number",
    "total_nights": "number",
    "total_cost": "number",
    "amenities": ["string"],
    "rating": "number (1-5)",
    "booking_url": "string (optional)"
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the requirements analysis, the following properties ensure the system behaves correctly across all valid inputs:

### Property 1: Complete Itinerary Structure
*For any* valid itinerary generation request, the generated itinerary should contain all required structural elements: day numbers, activities with time slots, accommodations with costs, transportation details, and weather information.
**Validates: Requirements 1.1, 1.2, 2.1, 3.1, 4.1**

### Property 2: Budget Compliance
*For any* generated itinerary, the total cost should never exceed the specified budget, and all cost components (accommodation, transportation, activities) should sum to the total cost.
**Validates: Requirements 2.2, 3.4, 3.5**

### Property 3: Activity Classification Completeness
*For any* activity in a generated itinerary, it should be classified as either indoor or outdoor and include weather suitability reasoning.
**Validates: Requirements 1.3, 4.3**

### Property 4: Travel Type Personalization
*For any* destination, generating itineraries with different travel types should produce different activity recommendations that align with the specified travel type.
**Validates: Requirements 1.4**

### Property 5: Time Slot Validity
*For any* generated itinerary, all time slots within a day should be non-overlapping, sequential, and have realistic durations.
**Validates: Requirements 1.5**

### Property 6: Weather-Appropriate Activity Selection
*For any* itinerary generated with poor weather conditions, the system should prioritize indoor activities and provide indoor alternatives for outdoor activities.
**Validates: Requirements 4.2, 4.4**

### Property 7: Storage Round-Trip Consistency
*For any* generated itinerary, storing it and then retrieving it by trip_id should return data identical to the original generation output.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4**

### Property 8: Input Validation Completeness
*For any* invalid input parameters (missing required fields, invalid formats, out-of-range values), the system should reject the request with descriptive error messages.
**Validates: Requirements 7.1, 7.2**

### Property 9: JSON Response Format Consistency
*For any* successful API response, the output should be valid JSON following the defined schema with consistent field names, data types, and structure.
**Validates: Requirements 6.4, 10.1, 10.2**

### Property 10: Cost Format Consistency
*For any* cost value in the response, it should be formatted as a positive number with appropriate currency handling and decimal precision.
**Validates: Requirements 10.3**

### Property 11: Date/Time Format Consistency
*For any* date or time field in the response, it should follow ISO 8601 format for consistent parsing and display.
**Validates: Requirements 10.5**

### Property 12: Glass Morphism UI Metadata Completeness
*For any* generated itinerary response, it should include ui_metadata with glass morphism compatibility flags, card layout information, and visual asset references.
**Validates: Requirements 11.1, 11.2, 11.3, 11.4**

### Property 13: External Service Error Handling
*For any* external service failure or malformed response, the system should handle the error gracefully and return appropriate error responses without crashing.
**Validates: Requirements 8.3, 8.5**

## Error Handling

### Error Response Format

All error responses follow a consistent JSON structure:

```json
{
  "error": {
    "code": "string",
    "message": "string",
    "details": "object (optional)",
    "timestamp": "string (ISO 8601)"
  }
}
```

### Error Categories

#### Input Validation Errors (400 Bad Request)
- **INVALID_DESTINATION**: Destination parameter missing or invalid
- **INVALID_DATE**: Date format incorrect or in the past
- **INVALID_DURATION**: Duration not within 1-30 day range
- **INVALID_BUDGET**: Budget zero, negative, or unreasonably low
- **INVALID_TRAVEL_TYPE**: Travel type not in allowed values

#### External Service Errors (502 Bad Gateway)
- **WEATHER_SERVICE_UNAVAILABLE**: OpenWeatherMap API unreachable
- **LLM_SERVICE_UNAVAILABLE**: AI service (Bedrock/OpenAI) unreachable
- **RATE_LIMIT_EXCEEDED**: External API rate limits exceeded

#### Internal Service Errors (500 Internal Server Error)
- **ITINERARY_GENERATION_FAILED**: AI service returned invalid response
- **STORAGE_ERROR**: DynamoDB operation failed
- **BUDGET_CALCULATION_ERROR**: Cost calculation logic failed

#### Not Found Errors (404 Not Found)
- **TRIP_NOT_FOUND**: Requested trip_id does not exist in database

### Retry Logic

**External API Calls**:
- **Weather API**: 3 retries with exponential backoff (1s, 2s, 4s)
- **LLM API**: 2 retries with exponential backoff (2s, 4s)
- **DynamoDB**: AWS SDK default retry logic (3 attempts)

**Circuit Breaker Pattern**:
- Open circuit after 5 consecutive failures
- Half-open after 30 seconds
- Close circuit after 3 successful requests

### Fallback Strategies

**Weather Service Failure**:
- Use cached weather data if available (up to 6 hours old)
- Generate itinerary with generic weather assumptions
- Include warning in response about weather data unavailability

**LLM Service Failure**:
- Fallback from Bedrock to OpenAI or vice versa
- Use template-based itinerary generation as last resort
- Return error if all AI services unavailable

## Testing Strategy

### Dual Testing Approach

The system employs both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
**Property Tests**: Verify universal properties across randomized inputs

### Property-Based Testing Configuration

**Framework**: Hypothesis (Python)
**Test Iterations**: Minimum 100 per property test
**Test Tagging**: Each property test references its design document property

**Example Property Test Structure**:
```python
@given(
    destination=text(min_size=1, max_size=100),
    start_date=dates(min_value=date.today()),
    duration=integers(min_value=1, max_value=30),
    budget=floats(min_value=100, max_value=50000),
    travel_type=sampled_from(['leisure', 'adventure', 'cultural', 'family'])
)
def test_complete_itinerary_structure(destination, start_date, duration, budget, travel_type):
    """
    Feature: ai-travel-planning-service, Property 1: Complete Itinerary Structure
    """
    # Test implementation
```

### Unit Testing Focus Areas

**Specific Examples**:
- Valid itinerary generation with known inputs
- Cost calculation accuracy with fixed prices
- Date/time parsing and formatting

**Edge Cases**:
- Minimum/maximum budget scenarios
- Single-day trips
- Invalid external API responses
- DynamoDB connection failures

**Integration Points**:
- API Gateway routing
- Lambda function invocation
- External service integration
- Error response formatting

### Test Data Management

**Mock Services**:
- OpenWeatherMap API responses
- LLM service responses (Bedrock/OpenAI)
- DynamoDB operations

**Test Fixtures**:
- Sample itinerary responses
- Weather forecast data
- Error response templates

### Performance Testing

**Load Testing**:
- Concurrent request handling (up to 100 requests/second)
- Lambda cold start optimization
- DynamoDB throughput validation

**Timeout Testing**:
- 30-second Lambda timeout compliance
- External API timeout handling
- Circuit breaker activation

### Monitoring and Observability

**CloudWatch Metrics**:
- Request count and error rates
- Lambda execution duration
- DynamoDB read/write capacity
- External API response times

**Custom Metrics**:
- Itinerary generation success rate
- Budget compliance rate
- Weather service availability
- Average cost per itinerary

**Alarms**:
- Error rate > 5%
- Average response time > 20 seconds
- External service failure rate > 10%
- DynamoDB throttling events