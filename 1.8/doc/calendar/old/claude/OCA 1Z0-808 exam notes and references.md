# OCA 1Z0-808 exam notes and references

Dec 22, 2026 · @Yitzpe Labs

The exam has 56 multiple-choice questions, lasts 120 minutes and needs 65% to pass, according to [Oracle’s exam page](https://www.oracle.com/jp/education/certification/certification-exam-list/java-se8-programmer-i-1z0-808-exam/). Oracle’s [MyLearn listing](https://mylearn.oracle.com/ou/exam/-/105037/110679/170387) is titled as retiring on 29 November 2027, so confirm it before you buy. Your study guide is from 2015 and quotes older ranges.

## Best practices

- Study about 90 minutes a day and type every example yourself, in a plain editor without autocomplete.
- Keep an error log: question, your answer, the rule you missed. Reread it every Friday.
- Book the exam in week 19 and aim for 80% on two mocks in a row before sitting it.

## Notes for exam day

- You have about 2 minutes per question. Mark long ones, move on and come back. Answer all of them.
- First ask whether the code compiles. Check line numbers, types, scope and missing returns before tracing output.
- When line numbers do not start at 1, assume the missing imports and class wrapper are correct.
- Read how many answers are required. Eliminate options that cannot all be true.
- Use the erasable board to track variable values and object references.
- Check the ID rules on [Pearson VUE](https://www.pearsonvue.com/) when you book. Scores appear in [CertView](https://certview.oracle.com/).

## Common errors

| Trap | Rule |
| --- | --- |
| Using == on strings | == compares references. Use equals() for content. |
| Calling equals() on StringBuilder | It compares references, not content. |
| Ignoring a String method result | Strings are immutable; assign the result. |
| Uninitialised local variable | Locals have no default value and reading one does not compile. |
| byte b = 10; b = b + 1; | b + 1 is an int, so it does not compile. b += 1 does. |
| long x = 3000000000; | The literal is an int and too large. Add L. |
| Missing break in switch | Execution falls through to the next case. |
| substring(a, b) | b is excluded. |
| list.remove(1) on Integer list | Removes index 1, not the value 1. |
| Adding to Arrays.asList() | Throws UnsupportedOperationException. |
| date.plusDays(1) alone | java.time objects are immutable. |
| Period.ofYears(1).ofWeeks(1) | of methods are static; only the last one counts. |
| Overriding with weaker access | Does not compile. |
| “Overriding” static or private methods | Static methods are hidden; private ones are not inherited. |
| Catching the superclass first | The later subclass catch is unreachable and does not compile. |
| Catching a checked exception never thrown | Does not compile. |

## Using practice material

Avoid sites selling “real exam dumps”. [Oracle’s program guidelines](https://www.oracle.com/education/certification/guidelines/) treat using or sharing them as fraud, with sanctions that include decertification and bans.

## Reference sites

| Site | Use it for |
| --- | --- |
| [Java 8 API](https://docs.oracle.com/javase/8/docs/api/) | Method signatures and behaviour |
| [Java Language Specification 8](https://docs.oracle.com/javase/specs/jls/se8/html/index.html) | Settling a disputed rule |
| [The Java Tutorials](https://docs.oracle.com/javase/tutorial/) | A second explanation of a topic |
| [Authors’ OCA page](https://www.selikoff.net/oca) | Updates to your study guide |
| [CodeRanch](https://coderanch.com/) | Certification forum and candidates’ exam reports |
| [Enthuware](https://www.enthuware.com/) | Paid mock exams |
| [Oracle certification guidelines](https://www.oracle.com/education/certification/guidelines/) | Retake and conduct rules |
