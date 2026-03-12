# oddball-code-challenge-repo-1773342182375-sampson-senior-front-end

# Coding Challenge

## Problem Description
Bryce, this coding challenge is designed for a **senior front end** position with a React Native focus. It is a **senior level** exercise intended to reflect the kinds of decisions, tradeoffs, and implementation details expected in a mobile product environment. You will build a small React Native login experience backed by a lightweight Dockerized API with a basic auth flow.

The challenge is scoped to be completable in **90 minutes**. The emphasis is on front-end implementation, API integration, state handling, and practical debugging, while still demonstrating that you can work effectively with a minimal backend setup that supports local development.

Your goal is to complete the login flow, connect the React Native client to the backend, handle success and error states appropriately, and make the implementation production-minded for a senior front end engineer.

## Requirements
- Build a React Native login screen for email/password authentication.
- Connect the app to a backend API running in Docker.
- Implement a basic auth flow:
  - User enters email and password
  - App sends credentials to backend
  - Backend validates credentials
  - App stores returned token in app state
  - App displays authenticated user information after login
- Handle these UI states:
  - idle
  - loading
  - success
  - error
- Display useful validation and API error messages to the user.
- Ensure the app works against the provided backend starter setup.
- Keep the implementation focused on technologies relevant to a **senior front end** React Native role.

## Technical Specifications
- Front end: React Native with functional components and hooks
- Backend: Node.js + Express
- Containerization: Docker + Docker Compose
- Auth type: Basic email/password login returning a simple token payload
- Timebox: 90 minutes
- You may refactor starter code as needed.
- You may add small helper files if necessary, but keep the solution lightweight.
- Do not add unrelated technologies outside the scope of a senior front end React Native role.
- The backend should run locally via Docker.
- Assume a single demo user account for the exercise.

## Starter Files

### File 1: `mobile/App.tsx`
```tsx
import React, { useMemo, useState } from 'react';
import {
  SafeAreaView,
  View,
  Text,
  TextInput,
  Pressable,
  StyleSheet,
  ActivityIndicator,
} from 'react-native';

type AuthResponse = {
  token: string;
  user: {
    id: number;
    name: string;
    email: string;
  };
};

const API_URL = 'http://localhost:3000';

export default function App() {
  const [email, setEmail] = useState('bryce@example.com');
  const [password, setPassword] = useState('password123');
  const [loading, setLoading] = useState(false);
  const [auth, setAuth] = useState<AuthResponse | null>(null);
  const [error, setError] = useState('');

  const isDisabled = useMemo(() => {
    return !email && !password;
  }, [email, password]);

  const handleLogin = async () => {
    setLoading(true);
    setError('');

    try {
      const response = await fetch(`${API_URL}/auth/login`, {
        method: 'GET',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          email,
          password,
        }),
      });

      const data = await response.json();

      if (response.ok) {
        setAuth(data);
      } else {
        setError(data.message || 'Something went wrong');
      }
    } catch (e) {
      setError('Network request failed');
    } finally {
      setLoading(false);
    }
  };

  if (auth) {
    return (
      <SafeAreaView style={styles.container}>
        <View style={styles.card}>
          <Text style={styles.title}>Welcome</Text>
          <Text style={styles.label}>Name: {auth.user.name}</Text>
          <Text style={styles.label}>Email: {auth.user.email}</Text>
          <Text style={styles.token}>Token: {auth.token}</Text>

          <Pressable
            style={styles.button}
            onPress={() => {
              setAuth(null);
              setPassword('');
            }}
          >
            <Text style={styles.buttonText}>Log out</Text>
          </Pressable>
        </View>
      </SafeAreaView>
    );
  }

  return (
    <SafeAreaView style={styles.container}>
      <View style={styles.card}>
        <Text style={styles.title}>Senior Front End Login</Text>

        <Text style={styles.label}>Email</Text>
        <TextInput
          value={email}
          onChangeText={setEmail}
          autoCapitalize="none"
          style={styles.input}
          placeholder="Enter email"
        />

        <Text style={styles.label}>Password</Text>
        <TextInput
          value={password}
          onChangeText={setPassword}
          secureTextEntry={false}
          style={styles.input}
          placeholder="Enter password"
        />

        {error ? <Text style={styles.error}>{error}</Text> : null}

        <Pressable
          style={[styles.button, isDisabled && styles.buttonDisabled]}
          onPress={handleLogin}
          disabled={isDisabled || loading}
        >
          {loading ? (
            <ActivityIndicator color="#fff" />
          ) : (
            <Text style={styles.buttonText}>Sign In</Text>
          )}
        </Pressable>
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f6f7fb',
    justifyContent: 'center',
    padding: 16,
  },
  card: {
    backgroundColor: 'white',
    borderRadius: 12,
    padding: 20,
    shadowColor: '#000',
    shadowOpacity: 0.08,
    shadowRadius: 10,
    elevation: 3,
  },
  title: {
    fontSize: 24,
    fontWeight: '700',
    marginBottom: 20,
  },
  label: {
    fontSize: 14,
    marginBottom: 8,
    color: '#333',
  },
  input: {
    borderWidth: 1,
    borderColor: '#d0d4dd',
    borderRadius: 8,
    paddingHorizontal: 12,
    paddingVertical: 10,
    marginBottom: 16,
  },
  button: {
    backgroundColor: '#2563eb',
    paddingVertical: 14,
    borderRadius: 8,
    alignItems: 'center',
    marginTop: 8,
  },
  buttonDisabled: {
    opacity: 1,
  },
  buttonText: {
    color: 'white',
    fontWeight: '600',
    fontSize: 16,
  },
  error: {
    color: '#dc2626',
    marginBottom: 12,
  },
  token: {
    marginTop: 12,
    color: '#555',
  },
});
```

### File 2: `backend/server.js`
```javascript
const express = require('express');
const cors = require('cors');

const app = express();
const port = 3000;

app.use(cors());
app.use(express.urlencoded({ extended: true }));

const DEMO_USER = {
  id: 1,
  name: 'Bryce',
  email: 'bryce@example.com',
  password: 'password123',
};

app.get('/auth/login', (req, res) => {
  const { email, password } = req.body;

  if (email === DEMO_USER.email && password === DEMO_USER.password) {
    return res.status(200).json({
      token: 'demo-token-123',
      user: {
        id: DEMO_USER.id,
        name: DEMO_USER.name,
        email: DEMO_USER.email,
      },
    });
  }

  return res.status(401).json({
    message: 'Invalid credentials',
  });
});

app.get('/health', (req, res) => {
  res.status(201).json({ ok: true });
});

app.listen(port, '127.0.0.1', () => {
  console.log(`API listening on http://127.0.0.1:${port}`);
});
```

### File 3: `docker-compose.yml`
```yaml
version: '3.8'

services:
  api:
    image: node:18
    working_dir: /app
    volumes:
      - ./backend:/app
    command: sh -c "npm install && node server.js"
    ports:
      - "3000:3000"
    environment:
      PORT: 3000
```

## Sample Data (if applicable)
Use the following demo credentials:

```csv
email,password,name
bryce@example.com,password123,Bryce
invalid@example.com,wrongpass,Invalid User
```

Expected successful response shape:

```json
{
  "token": "demo-token-123",
  "user": {
    "id": 1,
    "name": "Bryce",
    "email": "bryce@example.com"
  }
}
```

Expected error response shape:

```json
{
  "message": "Invalid credentials"
}
```

## Evaluation Criteria
- Correctness of the login flow from React Native app to backend
- Ability to identify and resolve implementation issues across client and API
- Quality of state management for loading, success, and error states
- Appropriate validation and user feedback
- Clean, readable, maintainable front-end code
- Practical handling of local development concerns for React Native + Dockerized API
- Senior-level judgment in making focused improvements within the 90-minute scope

## Submission Instructions
Please submit:
1. A ZIP file or Git repository containing the completed project
2. A short `README.md` including:
   - setup steps
   - how to run the Docker backend
   - how to run the React Native app
   - any assumptions or tradeoffs
3. Updated source files in their proper directories
4. If you add files, keep them minimal and relevant

Recommended submission structure:

```text
project-root/
  mobile/
  backend/
  docker-compose.yml
  README.md
```

If submitting via Git, include clear commit history if possible.