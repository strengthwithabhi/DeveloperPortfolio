# REST API Interaction & JSON Parsing Summary
> Student: Abhishek Mandal | Roll No: 2601010105 | Course: CSE103 Capstone (Q3 - CO3)

## 1. What is a REST API?
A REST API (Representational State Transfer Application Programming Interface) is a standardized architectural style that allows different software applications to communicate over the internet using standard HTTP methods such as GET, POST, PUT, and DELETE. Clients send requests to specific resource URLs (endpoints) and receive structured, lightweight data in JSON format.

## 2. HTTP Status Codes Observed
* 200 OK: Indicates that the HTTP GET request succeeded and the server returned the requested JSON payload (observed when fetching GitHub profile and JSONPlaceholder posts).
* 404 Not Found: Indicates that the server could not locate the requested resource or endpoint URL (e.g., querying a non-existent username or invalid endpoint).

## 3. jq Filter Breakdown
Command used: cat API/github_profile.json | jq '{name: .name, repos: .public_repos, followers: .followers, joined: .created_at}'
* { ... } (Object Construction): Builds a clean JSON object containing only the selected key-value pairs.
* .name: Extracts the user's display name (Abhishek Mandal).
* .public_repos: Extracts the total count of public repositories (6).
* .followers: Extracts the number of GitHub followers (0).
* .created_at: Extracts the ISO-8601 account creation timestamp (2026-10-27T14:41:43Z).
