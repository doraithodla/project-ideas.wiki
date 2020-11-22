Goal:

Collect SQL queries from open source projects on github to study them

Input:

1. Programming Language (like Python)
1. Number of projects to scan (n)

Output:

1. SQL queries in the project (note that some projects may be using ORMs like SQLAlchemy or internal ORMs like Django Projects)

Process:

1. Search for projects developed in the specified (user requested) programming language
1. Pick the top n projects (n=100 by default)
1. Analyze the repositories (that latest commits)
1. Find whether they use sql databases (a scan of import statements may be a good place to start)
1. Find the SQL strings and extract them (they may be buried in the code (which is bad) or in separate files or stored procedures)
