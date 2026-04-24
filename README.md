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

# 🚀 Final Note

- Avoid collision  
- Ensure scalability  
- Maintain high availability  
- Optimize DB operations  
- Use caching for performance  

---

# 👨‍💻 Author
Saptarshi Paul
