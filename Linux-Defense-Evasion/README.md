## Linux Process Hiding – libprocesshider

**Tool:** [libprocesshider](https://github.com/gianlucaborello/libprocesshider)

Explored Linux process hiding using `libprocesshider`, a shared library-based technique that leverages `LD_PRELOAD` to conceal selected processes from common process-monitoring utilities.

### Practical Testing

- Configured `libprocesshider` in a controlled Linux lab.
- Tested process visibility using `ps aux`.
- Compared process visibility before and after applying the technique.
- Tested process visibility using `top`.
- Inspected `/proc` to verify that the hidden process was still present.

### Key Concepts

- `LD_PRELOAD` and dynamic linking.
- Shared library interposition.
- Linux process enumeration.
- Process visibility and monitoring limitations.
- Rootkit-like process concealment behavior.

### Defensive Perspective

Although the process may disappear from certain user-space monitoring tools, it can remain visible through independent inspection methods. This highlights the importance of using multiple sources for process monitoring and investigation.
