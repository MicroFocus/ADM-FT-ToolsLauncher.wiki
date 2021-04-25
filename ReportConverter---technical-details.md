## Technical details of ReportConverter

### Conversion Map - `Junit`
#### One report conversion mode
| Junit element | UFT One GUITest | UFT One APITest | UFT One BPT |
| ---- | ---- | ---- | ---- |
| `testsuites` | Test | Test | Test |
| `testsuite` | `Iteration X / Action N`<br/>`Iteration X / Action N / Action Iteration Y` | `Iteration X / Activity N` | `... / Business Component N` |
| `testcase` | Step | Activity | Step _or_ Activity |

#### Aggregative report conversion mode (as of `1.0.20.1132`)
The aggregative Junit Xml report has the following mappings between the UFT report nodes and Junit elements:
| Junit element | UFT One report node |
| ---- | ---- |
| `testsuites` | Aggregative report |
| `testsuite` | GUITest / APITest / BPT |
| `testcase` | Step (for GUITest)<br/>Activity (for APITest)<br/>Step / Activity (for BPT) |

The testcase name in the Junit Xml report involves all the ancestor node types to distinguish among all other testcases:
| Test type | Junit `testcase` name pattern |
| ---- | ---- |
| GUITest | `Iteration X / Action N / Step M`<br/>`Iteration X / Action N / Action Iteration Y / Step M` |
| APITest | `Iteration X / Activity M` |
| BPT | `... / Business Component X / Step M`<br/>`... / Business Component X / Activity M` |