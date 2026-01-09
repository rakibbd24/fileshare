# Call Authorization API Documentation

## Overview
This API handles outbound call authorization and completion, including balance reservation, rate calculation, and call logging for both inbound and outbound calls.

---

## 1. Authorize Call

### Endpoint
```
POST /api/calls/authorize
```

### Description
Authorizes an outbound call by reserving balance from the user's account based on call rates. Returns the maximum call duration in seconds and the trusted caller number.

### Request Headers
```
Content-Type: application/json
Accept: application/json
```

### Request Body

| Field                | Type    | Required | Description                                           |
|---------------------|---------|----------|-------------------------------------------------------|
| `user_id`           | integer | Yes      | The ID of the user making the call                    |
| `call_uuid`         | string  | Yes      | Unique identifier for the call session                |
| `virtual_number_id` | integer | Yes      | ID of the virtual number to use as caller ID          |
| `destination_number`| string  | Yes      | The destination phone number (E.164 format recommended)|

### Request Example
```json
{
    "user_id": 19,
    "call_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "virtual_number_id": 5,
    "destination_number": "+12125551234"
}
```

### Success Response (200)

**Response Body:**
```json
{
    "status": true,
    "max_call_sec": 3600,
    "caller_number": "+19175551234"
}
```

| Field           | Type    | Description                                              |
|----------------|---------|----------------------------------------------------------|
| `status`       | boolean | Always `true` on success                                 |
| `max_call_sec` | integer | Maximum allowed call duration in seconds                 |
| `caller_number`| string  | The trusted virtual number to use as caller ID           |

### Error Response (402)

**Response Body:**
```json
{
    "status": false,
    "reason": "Insufficient balance"
}
```

| Field    | Type    | Description                    |
|---------|---------|--------------------------------|
| `status`| boolean | Always `false` on error        |
| `reason`| string  | Human-readable error message   |

### Possible Error Reasons

| Error Message                         | Cause                                                          |
|--------------------------------------|----------------------------------------------------------------|
| `Invalid or inactive virtual number` | Virtual number not found, doesn't belong to user, or inactive |
| `No rate found`                      | No call rate configured for the destination number            |
| `Insufficient balance`               | User balance is too low to place the call                     |

### Business Logic

1. **Virtual Number Validation**: Verifies the virtual number belongs to the user and is active
2. **Rate Lookup**: Finds the applicable rate for the destination number
3. **Balance Check**: Ensures user has sufficient balance (> connect fee)
4. **Duration Calculation**: Calculates maximum call duration based on available balance
5. **Balance Reservation**: Deducts reserved amount from balance and adds to `balance_hold`
6. **Session Creation**: Creates a `CallSession` record with rate snapshot and trusted caller number

### Security Features
- **Anti-Spoofing**: Only verified virtual numbers owned by the user can be used as caller ID
- **Pessimistic Locking**: User record is locked during transaction to prevent race conditions
- **Rate Snapshot**: Call rates are stored in the session to prevent rate changes mid-call

### Database Changes
- Decreases `users.balance`
- Increases `users.balance_hold`
- Creates `call_sessions` record with status `active`

---

## 2. Complete Call

### Endpoint
```
POST /api/calls/complete
```

### Description
Finalizes a call by calculating the actual charge (for outbound), refunding unused balance, and creating a call log entry. For inbound calls, only creates a log entry without any billing.

### Request Headers
```
Content-Type: application/json
Accept: application/json
```

### Request Body

| Field                | Type    | Required | Description                                                 |
|---------------------|---------|----------|-------------------------------------------------------------|
| `user_id`           | integer | Yes      | The ID of the user (must match the session for outbound)    |
| `call_uuid`         | string  | Yes      | The unique call identifier                                  |
| `destination_number`| string  | Yes      | The destination phone number                                |
| `direction`         | string  | Yes      | Call direction: `inbound` or `outbound`                     |
| `billsec`           | integer | Yes      | Actual call duration in seconds (0 or greater)              |
| `caller_number`     | string  | No       | Caller number (required for inbound, ignored for outbound)  |
| `status`            | string  | Yes      | Call status: `initiated`, `answered`, `completed`, `failed`, `no_answer` |

### Request Example (Inbound)
```json
{
    "user_id": 19,
    "call_uuid": "inbound-550e8400-e29b99",
    "caller_number": "+12125551234",
    "destination_number": "+19175551234",
    "direction": "inbound",
    "billsec": 45,
    "status": "completed"
}
```

### Request Example (Outbound)
```json
{
    "user_id": 19,
    "call_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "destination_number": "+12125551234",
    "direction": "outbound",
    "billsec": 120,
    "status": "completed"
}
```

### Success Response (200)

**Response Body:**
```json
{
    "status": true
}
```

| Field    | Type    | Description              |
|---------|---------|--------------------------|
| `status`| boolean | Always `true` on success |

### Error Response (409)

**Response Body:**
```json
{
    "status": false,
    "reason": "Call session not found"
}
```

| Field    | Type    | Description                    |
|---------|---------|--------------------------------|
| `status`| boolean | Always `false` on error        |
| `reason`| string  | Human-readable error message   |

### Possible Error Reasons (Outbound Only)

| Error Message              | Cause                                                    |
|---------------------------|----------------------------------------------------------|
| `Call session not found`  | No active session found for the call_uuid (outbound)     |
| `User not found`          | User from the session no longer exists (outbound)        |

### Business Logic

#### For Inbound Calls:
1. **Direct Logging**: Creates call log entry immediately
2. **No Billing**: Sets `reserved_amount` and `total_charged` to 0
3. **No Session Lookup**: Does not require a pre-existing call session
4. **Uses Provided Caller**: Saves the `caller_number` from the request

#### For Outbound Calls:
1. **Session Validation**: Loads the active call session created during authorization
2. **User Lock**: Locks the user record to prevent concurrent modifications
3. **Billing Calculation**: 
   - Applies minimum duration if actual duration is less
   - Rounds up to nearest increment (e.g., 6-second increments)
   - Calculates total charge = (billable_seconds × rate_per_sec) + connect_fee
4. **Refund Processing**:
   - Calculates unused amount: reserved - charged
   - Releases full reserved amount from `balance_hold`
   - Refunds unused portion back to `balance`
5. **Session Closure**: Marks the session as `completed`
6. **Call Logging**: Creates permanent call log with all details

### Billing Formula (Outbound)
```
billable_seconds = MAX(
    minimum_sec,
    CEIL(actual_seconds / increment_sec) × increment_sec
)

total_charged = (billable_seconds × rate_per_sec) + connect_fee
refund = reserved_amount - total_charged
```

### Status Values

| Status       | Description                                          |
|-------------|------------------------------------------------------|
| `initiated` | Call was initiated but not yet answered              |
| `answered`  | Call was answered                                    |
| `completed` | Call completed successfully                          |
| `failed`    | Call failed (network error, invalid number, etc.)    |
| `no_answer` | Call was not answered by the recipient               |

### Database Changes (Outbound)
- Decreases `users.balance_hold` (releases reserved amount)
- Increases `users.balance` (refunds unused portion)
- Updates `call_sessions.status` to `completed`
- Creates `call_logs` record

### Database Changes (Inbound)
- Creates `call_logs` record only

---

## Complete Workflow Example

### Step 1: Authorize Outbound Call
```bash
curl -X POST http://localhost/api/calls/authorize \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": 19,
    "call_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "virtual_number_id": 5,
    "destination_number": "+12125551234"
  }'
```

**Response:**
```json
{
    "status": true,
    "max_call_sec": 3600,
    "caller_number": "+19175551234"
}
```

### Step 2: Make the Call
- Use `max_call_sec` to set call timeout
- Use `caller_number` as the outbound caller ID
- Track actual call duration

### Step 3: Complete the Call
```bash
curl -X POST http://localhost/api/calls/complete \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": 19,
    "call_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "destination_number": "+12125551234",
    "direction": "outbound",
    "billsec": 120,
    "status": "completed"
  }'
```

**Response:**
```json
{
    "status": true
}
```

---

## Data Types Reference

### String Formats
- **call_uuid**: UUID v4 format or custom unique identifier (max 64 chars)
- **phone numbers**: E.164 format recommended (e.g., +12125551234), max 32 chars
- **direction**: Enum: `inbound` | `outbound`
- **status**: Enum: `initiated` | `answered` | `completed` | `failed` | `no_answer`

### Numeric Precision
- **balance amounts**: Decimal(18,6) - supports up to 12 digits with 6 decimal places
- **billsec**: Integer - seconds (0 or positive)
- **max_call_sec**: Integer - seconds
- **user_id**: Unsigned big integer
- **virtual_number_id**: Unsigned big integer

---

## Error Handling

### HTTP Status Codes
- **200 OK**: Request successful
- **402 Payment Required**: Insufficient balance or authorization failure
- **409 Conflict**: Call completion failure (session not found, etc.)
- **422 Unprocessable Entity**: Validation error (invalid field values)

### Validation Errors (422)
```json
{
    "message": "The given data was invalid.",
    "errors": {
        "user_id": ["The user id field is required."],
        "direction": ["The selected direction is invalid."]
    }
}
```

---

## Security Considerations

1. **Anti-Spoofing Protection**: Caller numbers for outbound calls are derived from verified virtual numbers only
2. **Transaction Safety**: All balance operations use database transactions with pessimistic locking
3. **Rate Immutability**: Rates are snapshot at authorization time to prevent mid-call rate changes
4. **Session Validation**: Outbound completion requires matching call_uuid with active session
5. **User Verification**: Virtual numbers must belong to the requesting user

---

## Notes

- **Inbound calls** are logged but never charged
- **Outbound calls** must be authorized before completion
- **Balance holds** prevent double-spending during active calls
- **Minimum billing** applies even if call duration is shorter
- **Increment rounding** means a 7-second call with 6-second increments bills as 12 seconds
- **Failed/unanswered calls** should still call the complete endpoint to log and refund
