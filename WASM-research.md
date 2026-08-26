This page layouts my research about compiling `jorje` to WASM or Javascript to enable better performance for Prettier Apex.

For a lot of these methods, I use a simplied `DirectApex.cls` next to `Apex.cls` with fewer integration, so that I can rule out all unnecessary dependencies.

```java
package net.dangmai.serializer;

import apex.jorje.data.Locations;
import apex.jorje.semantic.compiler.SourceFile;
import apex.jorje.semantic.compiler.parser.ParserEngine;
import apex.jorje.semantic.compiler.parser.ParserOutput;
import java.io.IOException;

public class DirectApex {

  public static void getAST(Boolean anonymous) throws IOException {
    String sourceCode = "public class Test { }";
    SourceFile sourceFile = SourceFile.builder().setBody(sourceCode).build();
    ParserEngine engine;
    if (anonymous) {
      engine = ParserEngine.get(ParserEngine.Type.ANONYMOUS);
    } else {
      engine = ParserEngine.get(ParserEngine.Type.NAMED);
    }
    Locations.useIndexFactory(); // without this, comments won't be retained correctly
    ParserOutput output = engine.parse(
      sourceFile,
      ParserEngine.HiddenTokenBehavior.COLLECT_COMMENTS
    );
  }

  public static void main(String[] args) throws IOException {
    getAST(false);
  }
}

```

# Bytecoder

## Links

- Getting Started: https://mirkosertic.github.io/Bytecoder/chapter-1/page-1-a/

## Steps

```bash
cd packages/apex-ast-serializer/parser
wget https://repo.maven.apache.org/maven2/de/mirkosertic/bytecoder/bytecoder-cli/2024-05-10/bytecoder-cli-2024-05-10-executable.jar
mkdir bytecoder-output
pnpm nx run --skip-nx-cache apex-ast-serializer:build && java -jar bytecoder-cli-2024-05-10-executable.jar compile js -classpath=./build/classes/java/main,../libs/apex-jorje-lsp.jar,./build/libs/parser-1.0-SNAPSHOT.jar -mainclass=net.dangmai.serializer.DirectApex -builddirectory=./bytecoder-outpu
```

## Findings

Bytecoder still lacks full coverage of JDK. I run into this issue: `Caused by: java.lang.IllegalStateException: No such method : java/lang/Integer.highestOneBit(I)I`.
Attempts to patch this method into ByteCoder has not been successful. I've tried to add a custom `TInteger.java` with the missing method into the package `package de.mirkosertic.bytecoder.classlib.java.lang` but it doesn't seem to picked up.

# J2CL

## Links

- Getting Started: https://github.com/google/j2cl/blob/master/docs/getting-started.md

## Findings

- Need actual source code to compile. Idea: we could use [vineflower](https://github.com/Vineflower/vineflower) to decompile jorje to sources, then run it through J2CL.
- After jumping through the hoops of decompiling + setting up Bazel, we are still running into errors with [log](https://github.com/user-attachments/files/17198043/j2cl-errors.log)
- It looks like J2CL is still missing quite a few standard libraries. I tried removing as much dependencies as possible from jorje JAR file, but there are still a lot of errors left. Some modules jumped out at me right off the bat: `java.time.*`, `java.text.*` which are used by `jorje`.
- List of supported modules are here: https://github.com/google/j2cl/tree/master/jre


# GraalVM to WASM

Now has its own page: [[GraalVM WASM research|GraalVM-WASM-research]].

## Links

- Issue: https://github.com/oracle/graal/issues/3391

## Findings

- Revisited 2026-08. The backend is called Web Image (`native-image --tool:svm-wasm`), and it is much newer than the 2021 issue suggests: it has appeared in exactly one release note, 25.1 on 2026-06-30.
- It compiles the full parser including jorje with zero reachability config, and produces a byte-identical AST. None of the blockers from the approaches above apply, because Web Image consumes bytecode and reuses the Native Image closed-world machinery.
- Not shippable yet, but for different reasons: Oracle GraalVM only, `System.in` is unimplemented, and startup costs ~450 ms of WasmGC image-heap construction. See the dedicated page for numbers and workarounds.

# TeaVM

## Links

- WIP Branch: https://github.com/dangmai/prettier-plugin-apex/tree/experimental-teavm
- Getting Started: https://teavm.org/docs/intro/getting-started.html
- Supported standard libraries: https://teavm.org/jcl-report/recent/jcl.html

## Findings

- After adding a bunch of stubs for classes/interfaces not implemented by TeaVM, I run into this one that I can't fix: [teavm.log](https://github.com/user-attachments/files/17264448/teavm.log) It's basically not letting me patch ClassLoader to support `getPlatformClassLoader` method.
- It looks like TeaVM can't transpile the full Guava library, which jorje uses. See this issue: https://github.com/konsoletyper/teavm/issues/342
- Apparently there's no way to add single missing methods to `classlib` based on this answer: https://groups.google.com/g/teavm/c/G2nY5Uv__Bw/m/gmgrl57fAAAJ (`For individual method of a class there's no solution.`)
- Breakthrough! ESM JS has been exported.
