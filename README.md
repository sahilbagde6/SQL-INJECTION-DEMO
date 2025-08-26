# SQL-INJECTION-DEMO
Educational SQL Injection demo project

import sqlite3

# Database setup
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# Create table if not exists
cursor.execute("CREATE TABLE IF NOT EXISTS users (username TEXT, password TEXT)")
conn.commit()

# Insert dummy data
cursor.execute("DELETE FROM users")  # clear old data
cursor.execute("INSERT INTO users VALUES ('admin', 'admin123')")
cursor.execute("INSERT INTO users VALUES ('sahil', 'password123')")
cursor.execute("INSERT INTO users VALUES ('guest', 'guest123')")
conn.commit()

print("Database ready with sample users!\n")

# Simulating a vulnerable login (without parameterized queries)
def insecure_login(username, password):
    query = f"SELECT * FROM users WHERE username='{username}' AND password='{password}'"
    print("Executing Query:", query)  # Debug: shows actual query
    result = cursor.execute(query).fetchone()
    return result

# Normal login
print("🔑 Try normal login")
user = insecure_login("sahil", "password123")
print("Login Success ✅\n" if user else "Login Failed ❌\n")

# SQL Injection attempt
print("💉 SQL Injection attempt with: ' OR '1'='1")
user = insecure_login("' OR '1'='1", "' OR '1'='1")
print("Login Success ✅ (SQL Injection Worked!)\n" if user else "Login Failed ❌\n")

conn.close()
