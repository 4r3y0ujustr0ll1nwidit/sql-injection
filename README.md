# sql-injection
import sqlite3

# --- Setup: Create a simple, vulnerable database ---
conn = sqlite3.connect(':memory:') # Use an in-memory database for testing
cursor = conn.cursor()

# Create a sample 'users' table
cursor.execute('''
    CREATE TABLE users (
        id INTEGER PRIMARY KEY,
        username TEXT NOT NULL,
        password_hash TEXT NOT NULL
    )
''')

# Insert some sample data
cursor.execute("INSERT INTO users (username, password_hash) VALUES (?, ?)", ('alice', 'a58b'))
cursor.execute("INSERT INTO users (username, password_hash) VALUES (?, ?)", ('bob', 'b12c'))
conn.commit()
print("Database setup complete.")
print("-" * 40)


# --- 🛑 The SECURE Way (Parameterized Query) ---
def get_user_secure(username_input):
    """
    Retrieves user data using a secure, parameterized query.
    This PREVENTS SQL Injection.
    """
    
    # 1. Define the SQL query with a placeholder (?)
    sql_query = "SELECT username, password_hash FROM users WHERE username = ?;"
    
    # 2. Execute the query: Pass the user input as a TUPLE in the second argument.
    # The database engine handles sanitization.
    cursor.execute(sql_query, (username_input,)) 
    
    user_record = cursor.fetchone()
    
    if user_record:
        print(f"✅ SECURE: Found user '{username_input}'. Data: {user_record}")
    else:
        print(f"✅ SECURE: User '{username_input}' not found.")
        
# --- Test 1: Normal, safe input ---
get_user_secure('alice')

# --- Test 2: Malicious input attempt ---
# This input is an attempt to inject an 'OR 1=1' clause to bypass a password check
malicious_input = "' OR '1'='1"
print(f"\nAttempting injection with input: {malicious_input}")
get_user_secure(malicious_input) 

# --- Verification of Security ---
# In the secure function, the entire string "' OR '1'='1" 
# is treated as a single literal username, which does not exist, 
# and the query fails gracefully without executing the malicious code.

print("-" * 40)
print("The attempted injection failed because the input was treated as data, not code.")

# Close the database connection
conn.close()




SOMEONE HELP ME MAKE THIS AHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHH
