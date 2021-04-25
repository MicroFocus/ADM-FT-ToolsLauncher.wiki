## Conversion Map - `Junit`
### One report conversion mode
| UFT One | Junit `testsuites` | Junit `testsuite` | Junit `testcase` |
| ---- | ---- | ---- | ---- |
| GUITest | test | action _or_ action iteration | step |
| APITest | test | iteration | activity |
| BPT | test | business component | step _or_ activity |

#### Junit `testsuite` name convention for one report
| UFT One | Junit `testsuite` name convention |
| ---- | ---- |
| GUITest | `Iteration N / Action X`<br/>`Iteration N / Action M / Action Iteration X` |
| APITest | `Iteration X` |
| BPT | `... / Business Component X` |

### Aggregative report conversion mode (as of `1.0.20.1132`)
| UFT One | Junit `testsuites` | Junit `testsuite` | Junit `testcase` |
| ---- | ---- | ---- | ---- |
| GUITest | aggregative report | test | step |
| APITest | aggregative report | test | activity |
| BPT | aggregative report | test | step _or_ activity |

#### Junit `testcase` name convention for aggregative report
| UFT One | Junit `testcase` name convention |
| ---- | ---- |
| GUITest | `Iteration N / Action M / Step X`<br/>`Iteration N / Action M / Action Iteration K / Step X` |
| APITest | `Iteration N / Activity X` |
| BPT | `... / Business Component N / Step X`<br/>`... / Business Component N / Activity X` |