# Assignment — Creating an tiplink like website with jupiter and tensor integration.

## Architecture

```mermaid
flowchart LR
    subgraph Frontend
    end

    subgraph Backend
        direction TB
        API["
        POST /signup
        POST /signin
        GET /user
        GET /quote
        POST /swap
        POST /send
        GET /balance/sol
        GET /balance/tokens
        "]
    end

    subgraph DBs[ ]
        direction TB
        MPC1[MPC 1] --> DB1[(DB)]
        MPC2[MPC 2] --> DB2[(DB)]
        MPC3[MPC 3] --> DB3[(DB)]
    end

    Frontend --> API
    API --> Postgres[(Postgres)]
    API --> MPC1
    API --> MPC2
    API --> MPC3
    API --> SolanaRPC[Solana RPC]

    Postgres --> Indexer[Index er]
```

### Primary Backend

**User should be able to**

1. Sign up/Sign in
2. See their public address created via an MPC
3. As the backend to sign a txn
   1. Send SOL
   2. Send Tokens
   3. Get quote and Swap on JUP

### Indexer

You are also supposed to index the `user balances` in a postgres DB. All token balances should be returned to the frontend from postgres.

# Spec

<aside>
💡

All authenticated requests should send an authorization `header` .
{

“Authorization”: “jwt”

}

</aside>

**Endpoint:** `/api/v1/signup`

**HTTP Method:** POST

Request Body:

```json
{
  "username": "harkirat@gmail.com",
  "password": "123123"
}
```

**Response:**

- `200`: Authentication successful (return token)

```json
{
  "message": "signed up successfully"
}
```

- `401`: Invalid credentials
- `500`: Internal server error

**Endpoint:** `/api/v1/signin`

**HTTP Method:** POST

Request Body:

```json
{
  "username": "harkirat@gmail.com",
  "password": "123123"
}
```

**Response:**

- `200`: Authentication successful (return token)

```json
{
  "token": "jwt_token"
}
```

- `401`: Invalid credentials
- `500`: Internal server error

---

**Endpoint:** `/api/v1/user`

**HTTP Method:** GET

No request body required (empty JSON or no content).

**Response:**

- `200`: User profile data

```json
{
  "email": "user_email"
}
```

- `401`: Unauthorized (requires authentication)
- `500`: Internal server error

---

**Endpoint:** `/api/v1/quote`
Slippage should be set to 0.5% directly on the backend

**HTTP Method:** POST

Request Body:

```json
{
  "inputMint": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
  "outputMint": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
  "inAmount": 100000000 // with decimals
}
```

**Response:**

- `200`: Quote generated successfully. Should return the worst price that the user is going to get back (slippage maxed)

```json
{
	"outAmount": 10000030.
	"id": "uuid"
}
```

- `400`: Invalid input or insufficient balance
- `500`: Internal server error

---

**Endpoint:** `/api/v1/swap`

**HTTP Method:** POST

Request Body:

```json
{
  "id": "uuid_from_last_step"
}
```

**Response:**

- `200`: Swap initiated successfully
- `400`: Invalid input or insufficient balance
- `500`: Internal server error

---

**Endpoint:** `/api/v1/send`

**HTTP Method:** POST

Request Body:

```json
{
	"to": "to_address",
	"amount": 100000000, // with decimals
	"mint"?: "token_mint"
}
```

**Response:**

- `200`: Solana sent
- `400`: Invalid input or insufficient balance
- `500`: Internal server error

**Endpoint:** `/api/v1/balance/sol`

**HTTP Method:** GET

**Response:**

- `200`: Solana Balance

```json
{
  "balance": 10000000 // returns lamports
}
```

- `500`: Internal server error

**Endpoint:** `/api/v1/balance/tokens`

**HTTP Method:** GET

Request Body:

```json
{
  "balance": 10000000 // returns lamports
}
```

**Response:**

- `200`: Token balances

```json
{
	{
		"balance": 10000000,
		"tokenMint": "",
		"symbol": "USDC",
		"decimals": 6
	}
}
```

- `500`: Internal server error

---

# Poller spec

Whenever a new user signs up, we need to start listening to all token balance change txns happening on their account.

Updates should be shoved in a database. Backend endpoints should pick up user balances from here.

# MPC Server schema

DB
KeyShares

| user_id | publicKey | privateKey |
| ------- | --------- | ---------- |
| 1       | pub1kk.   | kasdsd     |

---

# Difficult bits

1. Writing a dynamic indexer (addresses keep on changing)
2. Middlewares
   1. One for user auth
   2. One for backend to MPC communication
   3. Finding a free yellowstone RPC
