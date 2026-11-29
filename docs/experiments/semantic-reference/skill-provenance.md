# Comparison skill provenance

Historical tool output identifies nihongo **3.1.1** and yomiyasu **3.4.1**. Lite runs loaded the `ALWAYS.md` shipped
with nihongo 3.1.1. The logs retain version information and the file sizes reported in the
[experiment summary](./README.md). Source commit SHAs and digests taken at execution time are unavailable.

The table records SHA-256 digests calculated later from the installed copies, which report the same versions and
file sizes. Use them to identify the available comparison inputs. Matching version and size alone cannot establish
that every historical read had identical bytes.

| Installed file | Version | Bytes | Whole-file SHA-256 |
| --- | --- | ---: | --- |
| `nihongo/SKILL.md` | 3.1.1 | 14,345 | `1117a827a7615906d8c2bbcc5a77cea3353213ae0aa89991434ef0f87c32df7a` |
| `nihongo/ALWAYS.md` | 3.1.1 | 3,341 | `71e65072df64f857f4e31c4ecff34aa966ba938cd44ed219bd2bea55ce99506e` |
| `yomiyasu/SKILL.md` | 3.4.1 | 43,046 | `e12341e6a5ca956be2589cfcd5fa5675913add02ddd168c5d5cd04f0b22fb709` |

For the installed SKILL.md instruction bodies, exclude the YAML frontmatter and its separating blank line:

| Body | Bytes | SHA-256 |
| --- | ---: | --- |
| nihongo | 13,818 | `6d7ea6d156ad0f5b40e11c510571a3635bee22ec6bf3ac0ed442c5c880b1f22d` |
| yomiyasu | 41,885 | `279db5e8e1cdd5f629e324671b4af4f93f102ed779e1574319cfbe66284e6f9c` |

For future runs, record the provenance and digests of every reference file or executable that the tested condition
actually uses. Record instruction text delivered to the model separately if tool output is truncated.
