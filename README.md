# Shivam Her Prasad

I’m a Staff Software Engineer at Google working on payments, subscription billing, and order management at YouTube.

**What happens if a payment succeeds but the response never arrives?** A timeout tells the caller it didn’t get an answer. It doesn’t tell the caller whether money moved. I’m interested in how distributed systems make retries safe, reconcile inconsistent records, and test recovery from partial failures.

## What I look for in research software

- Can a new user reproduce the paper’s main result from the documented setup?
- Do the tests check the final state after a failure, not just the response code?
- Can users tell which operations are safe to retry and which need reconciliation?

I also use AI-assisted development tools in my day-to-day work. I’m interested in how developers check the changes these tools suggest.

## Earlier projects

- [PostgreSQL grouping operations](https://github.com/shivamh71/postgresql): A project patch for PostgreSQL 9.3.5 that implements `GROUP BY ROLLUP` and `GROUP BY CUBE`, with sample data to try the queries.
- [Compiler extensions](https://github.com/shivamh71/cfglpCompiler): A team project extending a C++ language processor with control flow, function calls, and changes to register allocation.

I write here in a personal capacity.
