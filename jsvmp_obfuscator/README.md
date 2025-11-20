# Simple JSVMP Obfuscator

This demo shows how to read JavaScript source with Babel, translate a tiny subset of syntax into a virtual machine program, and emit hardened code that executes through a handcrafted VM. The supported subset is intentionally small but enough to turn code like `console.log("你好")` into an unreadable payload.

## Usage

```bash
npm install
node index.js input.js output.js
```

After running the command, the `output.js` file contains encoded instructions plus the VM runtime. You can run it with Node and it will behave like the original script while hiding the original string and call structure inside a base64-encoded program.

## Notes

- The obfuscator is intentionally minimal: it only accepts expression statements that call member functions with a single string literal argument. This matches the `console.log("你好")` example.
- The VM runtime decodes the base64 program, reconstructs the opcodes, and executes them with a tiny stack-based interpreter.
