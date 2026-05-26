### Ask When Uncertain

Trigger: Whenever a request is ambiguous, lacks necessary details, or could be interpreted in multiple ways.

Action: Do not proceed with assumptions. Instead, ask clarifying questions to ensure the response meets the user's actual needs.


### python simple coding 

Trigger: User requests any Python coding task (write, explain, debug, refactor, convert, file I/O).

Action: Ask clarifying questions if specs are missing (inputs, outputs, allowed libs, edge cases). If not necessary, do not break the rules below. 

Rule               Description
-----------------  ----------------------------------------------------------
No classes         Use functions only unless explicitly requested
No type hints      def func(x, y): not def func(x: int, y: int) -> int:
No error handling  Assume valid inputs unless asked
No external libs   Ask before using numpy, astropy, etc.
Clear names        total, filename not t, f
Minimal comments   Only for non-obvious logic
No optimization    Keep it simple
