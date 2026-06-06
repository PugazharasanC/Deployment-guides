# Frontend Still Calling `localhost` After Backend Deployment

## The Situation

You have built a MERN application.

Everything works perfectly on your laptop.

The backend has already been deployed and is available through a public URL such as:

```text
https://your-backend-url.com
```

However, the frontend is still making API calls to:

```text
http://localhost:5000
```

As a result, the deployed application is unable to communicate with the deployed backend.

---

# Is This a Serious Problem?

No.

This is one of the most common deployment issues in MERN projects.

The good news is:

* Your application logic is already working.
* Your backend is already deployed.
* Your database connection is already working.
* Only the API endpoint location needs to be updated.

In most cases, this issue can be fixed in a few minutes.

---

# Why Is This Happening?

When developing locally, the frontend and backend usually run on the same machine.

For example:

```text
Frontend
    |
    |
localhost:5000
    |
Backend
```

A typical API call looks like:

```javascript
axios.get("http://localhost:5000/api/users");
```

or

```javascript
fetch("http://localhost:5000/api/products");
```

The word `localhost` means:

> "Talk to a server running on this computer."

After deployment, your backend is no longer running on your computer.

It is running somewhere on the internet:

```text
Frontend
    |
    |
https://your-backend-url.com
    |
Backend
```

If the frontend still tries to call `localhost`, the request fails because there is no backend running on the visitor's machine.

---

# Available Solutions

Below are the common ways developers solve this problem.

Ordered from easiest to most professional.

| Option                           | Difficulty | Suitable for Students | Used in Companies |
| -------------------------------- | ---------- | --------------------- | ----------------- |
| Find & Replace localhost URLs    | Very Easy  | ✅ Yes                 | ❌ No              |
| Frontend `.env` File             | Easy       | ✅ Yes                 | ✅ Yes             |
| API Configuration Layer + `.env` | Medium     | ✅ Good Learning       | ✅ Yes             |
| Multiple Environment Management  | Advanced   | ❌ Not Required        | ✅ Yes             |

---

# Option 1: Find & Replace (Fastest Solution)

## Difficulty

⭐ Very Easy

## When To Use

Use this if:

* You need the project working today.
* It is a college project.
* It is a portfolio project.
* You are learning deployment for the first time.

---

## How It Works

Simply replace every occurrence of:

```text
http://localhost:5000
```

with:

```text
https://your-backend-url.com
```

---

## Example 1

Before:

```javascript
axios.get("http://localhost:5000/api/users");
```

After:

```javascript
axios.get("https://your-backend-url.com/api/users");
```

---

## Example 2

Before:

```javascript
fetch("http://localhost:5000/api/products");
```

After:

```javascript
fetch("https://your-backend-url.com/api/products");
```

---

## Example 3

Before:

```javascript
axios.post(
  "http://localhost:5000/api/login",
  formData
);
```

After:

```javascript
axios.post(
  "https://your-backend-url.com/api/login",
  formData
);
```

---

## Using VS Code Find & Replace

Open your frontend project.

Press:

### Windows

```text
Ctrl + Shift + H
```

### Mac

```text
Cmd + Shift + H
```

Find:

```text
http://localhost:5000
```

Replace:

```text
https://your-backend-url.com
```

Click:

```text
Replace All
```

---

## Verify

Search for:

```text
localhost
```

Expected result:

```text
No results found
```

---

## Advantages

* Extremely simple.
* Fastest solution.
* No new concepts required.

---

## Disadvantages

Imagine your application grows to:

* 20 files
* 50 API calls
* 100 API calls

If the backend URL changes later, you must search and replace again.

This becomes difficult to maintain.

---

## Recommendation

✅ Good for student projects.

❌ Not recommended for production applications.

---

# Option 2: Frontend Environment Variables (.env)

## Difficulty

⭐⭐ Easy

## Industry Usage

This is the most common approach used in professional applications.

---

## Why Use This Method?

Instead of storing the backend URL in many places, store it once.

If the backend URL changes later, you only update one file.

---

## Step 1: Create a Frontend .env File

In the frontend root folder:

```text
frontend/
│
├── src/
├── public/
├── package.json
├── vite.config.js
└── .env
```

Create:

```text
.env
```

---

## Step 2: Add the Backend URL

```env
VITE_API_URL=https://your-backend-url.com
```

Important:

For Vite applications, environment variables must begin with:

```text
VITE_
```

---

## Step 3: Update API Calls

Before:

```javascript
axios.get("http://localhost:5000/api/users");
```

After:

```javascript
axios.get(
  `${import.meta.env.VITE_API_URL}/api/users`
);
```

---

## Another Example

Before:

```javascript
fetch("http://localhost:5000/api/products");
```

After:

```javascript
fetch(
  `${import.meta.env.VITE_API_URL}/api/products`
);
```

---

## Login Example

Before:

```javascript
axios.post(
  "http://localhost:5000/api/login",
  loginData
);
```

After:

```javascript
axios.post(
  `${import.meta.env.VITE_API_URL}/api/login`,
  loginData
);
```

---

## Advantages

* Easy to maintain.
* Backend URL exists in one place.
* Easy to change environments.
* Common industry practice.

---

## Disadvantages

* Requires learning environment variables.
* Slightly more setup initially.

---

## Recommendation

✅ Recommended for students.

✅ Recommended for internships.

✅ Recommended for production projects.

✅ Expected knowledge for most frontend developers.

---

# Option 3: API Configuration Layer

## Difficulty

⭐⭐⭐ Medium

This method is often combined with `.env`.

Instead of accessing environment variables everywhere, create one configuration file.

---

## Example

Create:

```text
src/config/api.js
```

Contents:

```javascript
const API_URL = import.meta.env.VITE_API_URL;

export default API_URL;
```

---

Use it like this:

```javascript
import API_URL from "./config/api";

axios.get(`${API_URL}/api/users`);
```

---

Another example:

```javascript
import API_URL from "./config/api";

axios.post(
  `${API_URL}/api/login`,
  loginData
);
```

---

## Advantages

* Cleaner code.
* Easier maintenance.
* Better organization.
* Common in larger projects.

---

## Disadvantages

* Slightly more setup.
* Not necessary for small projects.

---

## Recommendation

✅ Good learning practice.

✅ Common in professional projects.

---

# Option 4: Multiple Environment Setup

## Difficulty

⭐⭐⭐⭐ Advanced

Large teams often maintain multiple environments.

For example:

```text
Development
Testing
Staging
Production
```

Each environment has a different backend URL.

---

## Example

Development:

```env
VITE_API_URL=http://localhost:5000
```

Testing:

```env
VITE_API_URL=https://test-api.company.com
```

Production:

```env
VITE_API_URL=https://api.company.com
```

---

## Why Companies Use This

Developers can move between environments without changing application code.

Only configuration changes.

---

## Recommendation

Useful later in your career.

Not necessary for solving the current problem.

---

# Comparison Table

| Feature                     | Find & Replace | .env        | API Config + .env | Multi Environment |
| --------------------------- | -------------- | ----------- | ----------------- | ----------------- |
| Easy to Learn               | ⭐⭐⭐⭐⭐          | ⭐⭐⭐⭐        | ⭐⭐⭐               | ⭐⭐                |
| Fast to Implement           | ⭐⭐⭐⭐⭐          | ⭐⭐⭐⭐        | ⭐⭐⭐               | ⭐⭐                |
| Good for College Projects   | ✅              | ✅           | ✅                 | ❌                 |
| Good for Portfolio Projects | ✅              | ✅           | ✅                 | ❌                 |
| Good for Production Systems | ❌              | ✅           | ✅                 | ✅                 |
| Used by Companies           | Rarely         | Very Common | Very Common       | Very Common       |
| Easy to Maintain            | ❌              | ✅           | ✅                 | ✅                 |
| Scales Well                 | ❌              | ✅           | ✅                 | ✅                 |

---

# Final Recommendation

If your goal is:

> "I need my project deployed and working quickly."

Use:

### Option 1

Find & Replace using VS Code.

---

If your goal is:

> "I want to learn the approach used in professional software development."

Use:

### Option 2

Frontend `.env` file with:

```env
VITE_API_URL=https://your-backend-url.com
```

and:

```javascript
import.meta.env.VITE_API_URL
```

---

If you continue building more projects in the future, move toward:

### Option 3

API Configuration Layer + `.env`

This is a common structure used in many professional React applications.

---

## Key Takeaway

The deployment itself is not the problem.

The real issue is:

```text
The frontend still believes the backend lives at localhost.
```

The solution is simply to teach the frontend where the deployed backend actually lives.

How you do that depends on the size of the project and the level of professionalism you want to achieve.
