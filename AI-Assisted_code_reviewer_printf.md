## 1. Introduction

I have a custom printf in C. I asked an AI to review part of it and checked whether its advice was right. I did not change the code. Files reviewed: _putchar.c, print_number.c, print_string.c.

## 2. Focus Area

Error handling and integer safety. I chose it because C is risky here: undefined behavior, ignored return values, and unsafe pointers. AI often guesses in these areas.

## 3. AI Prompt (verbatim)

You are a senior C engineer. Review this custom printf code for undefined behavior, memory safety, integer overflow, error handling, and return values. For each issue, give the severity,
explain why it is a problem, and say if it breaks the C standard or is only good practice. Do not comment on style. Rules: only write is allowed, no stdio, no malloc. [code pasted]

## 4. Summary of AI Feedback

The AI said:

"-num" may overflow in print_number.
"_putchar" errors are ignored or handled badly.
There is no buffering (one syscall per character).
"print_string" could read past the end of a string, and const and size_t would be better.

## 5. Critical Evaluation

-num overflow: wrong. The int is copied into a long first, so INT_MIN is safe on Linux 64-bit. The AI missed one real point: on systems where long is 32 bits, the bug would come back.
Error handling: right, but shallow. print_number adds the -1 from _putchar to the count, which corrupts it. print_string ignores errors completely. 
The two functions behave differently, and the AI did not notice because it read each one alone.

No buffering: true, but ignores context. It is slow, but the project rules may require this design.
Buffer overflow in print_string: wrong name. The loop stops at '\0'. A bad string causes an out-of-bounds read caused by the caller, not a bug in the function.
const and size_t: fine, but minor. They could also break the project's prototypes.
Score: one false alarm, two correct but shallow points, one mislabeled issue, and one missed issue.

## 6. Reflection on AI as a Reviewer

Strengths: Fast. Knows common patterns. Explains concepts well.
Limitations: Mixes up similar problems (overflow vs. over-read). Forgets project rules unless told. Looks at one function at a time.
Risks: A confident wrong answer can make you "fix" good code. Its fixes may use forbidden functions or add new bugs. A long list of findings can feel thorough when it is not.

## 7. Conclusion

Use AI as a first filter, not as a judge. Check every claim against the code, the C standard, and tools like Valgrind. For low-level C, a human must still reason about memory, lifetimes, and undefined behavior.
The more confident the AI sounds, the more carefully you should verify it.
