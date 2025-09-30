# 📡 API Testing Project – Wikipedia Search

This is a QA portfolio project where I designed and executed automated API test cases for the Wikipedia Search API using **Postman**.

## 📁 What’s Included

- **Postman Collection:** Complete suite of API tests for valid, invalid, and edge case scenarios.
- **Environment Variables:** Reusable setup for dynamic API testing.
- **Test Artifacts:** Automated assertions for response status, structure, and result validation.
- **Screenshots:** Proof of passing tests in Postman.

## 🧪 Test Scenarios

| Test Case | Description | Expected Result |
|-----------|------------|------------------|
| TC_API_001 | Valid search query (`New York`) | Status 200, results > 0 |
| TC_API_002 | Nonsense search (`@@@@@@@`) | Status 200, results ≤ 2 |
| TC_API_003 | Numeric search (`12345`) | Status 200, results ≥ 0 |

## 🛠️ Tools Used
- Postman
- JavaScript test scripts
- REST API validation
- Environment variables and reusable collections

---

📄 **How to Use:**  
Import the collection and environment into Postman, set your environment, and run all tests.
