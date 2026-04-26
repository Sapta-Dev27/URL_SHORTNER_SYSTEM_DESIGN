# 🔗 URL SHORTNER ( SYSTEM DESIGN )

---

# 📌 1. Functional Requirements :

### a) LONG URL → SHORT URL  
Get the long URL from the user and convert it into a short URL  

### b) Redirection of SHORT URL  
After the long URL is converted to a short URL, when the user clicks the short URL, it should redirect to the original / long URL  

### c) Generation of Alias / Tail  
www.leetocode.com/u/LONGURL → convert the long URL into some alias (6–8 characters)  

- Users can choose their custom alias  
- Alias must be unique in DB  
- If not unique → ask user to choose another  
- Else → system generates a unique random alias  

### d) User Profile Management and Dashboard Analytics  
Users can manage their profiles (email, password, mobile)  

Dashboard analytics should show:  
- Past URLs  
- Active URLs  

(Feature only for authenticated users)

### e) URL Expiry Features  
Long URLs can expire after a duration:  
- Custom: 5 days, 10 days  
- Default: 30 days  

---

# 📌 2. Non-Functional Requirements :

### a) System Availability  
System should be up 99.999% of the time  
No SPOF (Single Point of Failure)  

### b) Fast Response  
Request-response cycle should be fast  
Redirection should not take much time  

### c) Fast DB Operations  
Read/Write operations should be fast  

### d) Database Scalability  
System should handle 1M+ users daily  
Database must scale properly  
Should not become SPOF  

---

# 📌 3. High Level Design :

### a) Backend  
Microservice architecture (to avoid SPOF)  
- Node.js + Express  
- OR Java + Spring Boot  

### b) Frontend  
- React / Next.js / other frameworks  
Pages:
- Login  
- Signup  
- Dashboard Analytics  
- URL Shortener  

### c) Database  
- MongoDB or SQL DB  
- Should be scalable  
- Master-Slave architecture for read/write operations  

### d) Caching  
Use Redis  
Cache frequently used URLs  

---

# 📌 4. Low Level Design :

## 🔹 URL Shortening

Long URL → Short URL must ensure:  
- No collision  
- Unique ID for every URL  

### Approaches:

### 1. Random Generation
- Generate 6-character ID (A-Z, a-z, 0-9)  
- Problem: High chance of collision  

---

### 2. Counter + Base62 Encoding (Better)

- Counter is unique for each URL  
- Encode counter using Base62  
- Ensures no collision  

---

## 🔢 Base62 Concept

- A-Z → 26 chars  
- a-z → 26 chars  
- 0-9 → 10 chars  
👉 Total = 62 characters  

---

## 🔐 Encoding Algorithm

```cpp
string encode(long long num) {
    string chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
    string result = "";

    while (num > 0) {
        result += chars[num % 62];
        num /= 62;
    }

    reverse(result.begin(), result.end());
    return result;
}
```

---

## 🔓 Decoding Algorithm

```cpp
long long decode(string str) {
    string chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
    unordered_map<char, int> map;

    for (int i = 0; i < 62; i++) {
        map[chars[i]] = i;
    }

    long long num = 0;

    for (char c : str) {
        num = num * 62 + map[c];
    }

    return num;
}
```

---

## 🔹 API Design

### 1. Shorten URL
```
POST /api/shortner  
Input: Long URL  
Output: Short URL  
```

### 2. Redirection
```
GET https://myShortner/SHORTID  
→ Redirect to original URL  
```

### 3. Profile Management APIs
```
POST /login  
POST /register  
PUT /updateEmail  
PUT /updatePassword  
```

### 4. Analytics APIs
```
GET /api/dashboard/stats  
GET /api/url/visited/stats  
```

---

## 🔹 DB Design

### Table: URL Mappings

- URL_id → string (unique)  
- USER_id → string  
- Long_url → TEXT  
- SHORT_URL → string (unique)  
- Expires_at → DATETIME  
- Visited → number  
- Created_at → timestamp  

---
------------------------------------------------------------

## 📊 5) Capacity Estimation

### 🔹 a) Traffic Estimation

Lets say **10M+ users** hit the server every month.  
Hence:

```
10 Million / 30 days ≈ 3 lakh+ users daily
```

Hence our server should be capable of handling **3 lakh+ user requests per day**.

To be precise:

```
3 lakh users / (24 * 60 * 60)
= 300000 / 86400
≈ 4 users / second
```

👉 **HENCE OUR SERVER SHOULD BE CAPABLE OF HANDLING 4 USERS PER SECOND**

---

### 🔹 b) Storage Estimation

Lets calculate the storage for each URL hit:

- 1 URL → 500 bytes (LONG URL)  
- Metadata → 100 bytes (ShortURLid, expiresAt, createdAt, userId)

```
Total per URL = 500 + 100 = 600 bytes
```

---

#### 📦 Monthly Storage

```
10 Million URLs → 600 bytes each
= 6 GB storage per month
```

---

#### 📦 Yearly Storage

```
6 GB * 12 months = 72 GB per year
```

---

### 🔹 c) AWS Cost Estimation

AWS cost for servers should also be calculated.

The machine should be chosen as per the **capacity required**.

## 🚀 6) Caching Techniques

### 🔹 a) REDIS
REDIS can be used for caching purposes.

---

### 🔹 b) Mechanism

For every URL that is visited **100+ times**, cache it in the cache server.  
Hence, if visited again, it can be retrieved directly from the cache server.

**Caching Structure:**
```
Key   => LONG URL  
Value => SHORT URL  
TTL   => 24 hours  
```

---

### 🔹 c) Fallback Mechanism

If not present in the cache:
- Server will look into the DB  
- Retrieve data from DB  
- Store it again in the cache server for future references  

------------------------------------------------------------

## ⚡ 7) Scalability of the system

### 🔹 Horizontal Scaling

Horizontal Scaling is important as it manages the load of **10M+ users/month** on the server.  
It can be managed using AWS.

---

### 🧠 System Architecture

<img width="1535" height="581" alt="image" src="https://github.com/user-attachments/assets/f43eebd0-98a5-4b13-8447-3d9e73371d4f" />


------------------------------------------------------------

## 🗂️ 8) Database Sharding

Database sharding can also be done so that the load on every DB server is equally distributed.

Sharding can be done in such a way that every type of a LONG URL is redirected to a particular DB shard.

```
Short URL Routing:

'A' - 'M' => DB Shard - 2  
'N' - 'Z' => DB Shard - 3  
'0' - '9' => DB Shard - 1  
```

Hence, every URL (shortID) request would be redirected to a particular shard based on the type of the SHORT URL.

------------------------------------------------------------

## 🧩 9) Database Scaling

Master-Slave architecture should be used.

- READ operations → Slave nodes  
- WRITE operations → Master node  

The master node replicates data to all slave nodes.

**Failover Handling:**
- If MASTER node goes down  
- Any SLAVE node becomes the new MASTER  

------------------------------------------------------------

## 🔐 10) Rate Limiting and Security

### 🔹 a) RATE LIMITING

Various rate limiting algorithms can be applied:
- LEAKY BUCKET ALGORITHM  
- TOKEN BUCKET ALGORITHM  

Users are given tokens and can use a limited number within a time window.

If they exceed:
👉 TOKEN DEFICIENCY occurs due to the rate limiter.

```
Example:
1 token / sec  
10 tokens / min  
→ Max 10 requests per minute
```

---

### 🔹 b) URL Validation

Can be implemented in frontend:
- LONG URL should start with:
  - `https://`
  - `http://`

---

### 🔹 c) CAPTCHA VALIDATION

Used during:
- Register  
- Login  

---

### 🔹 d) DB Fallout

A DB fallout is another DB server placed in a different geographical location.

- Updates are synced periodically  
- Used when all DB nodes fail  

---

### 🔹 e) SERVER Fallout

Microservices architecture ensures:
- No Single Point of Failure  

If any server fails:
- Horizontal scaling routes requests to other servers  

------------------------------------------------------------

## 🚀 Final Note

- Avoid collision  
- Ensure scalability  
- Maintain high availability  
- Optimize DB operations  
- Use caching for performance  

---

## 👨‍💻 Author

**Saptarshi Paul**
