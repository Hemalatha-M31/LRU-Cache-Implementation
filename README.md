# LRU Cache Implementation in Java

## 📌 About the Project
This project implements a **Least Recently Used (LRU) Cache** using Java. It stores frequently accessed data and automatically removes the least recently used entry when the cache reaches its maximum capacity.

## 🚀 Features
- Add key-value pairs to the cache.
- Retrieve values using keys.
- Automatically evict the least recently used entry.
- Maintain a fixed cache capacity.
- Thread-safe operations using ReadWriteLock.
- Efficient cache management using LinkedHashMap.

## 🛠️ Technologies Used
- Java
- LinkedHashMap
- Java Collections Framework
- ReadWriteLock
- Object-Oriented Programming (OOP)

## ⚙️ How It Works
1. A new key-value pair is added using `put()`.
2. When a key is accessed using `get()`, it becomes the most recently used entry.
3. When the cache exceeds its capacity, the least recently used entry is automatically removed.

## ▶️ How to Run

**Step 1:** Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Open the project folder.

**Step 3:** Compile the Java file.

```bash
javac LRUCache.java
```

**Step 4:** Run the program.

```bash
java LRUCache
```

## 💻 Sample Output

```text
Initial Cache: {1=A, 2=B, 3=C}
After adding 4: {3=C, 1=A, 4=D}
Cache Size: 3
```

## 📚 Concepts Learned
- Java Generics
- HashMap and LinkedHashMap
- LRU Eviction Policy
- Exception Handling
- Thread Safety
- ReadWriteLock

## 👩‍💻 Author
Hemalatha M

GitHub: https://github.com/Hemalatha-M31
