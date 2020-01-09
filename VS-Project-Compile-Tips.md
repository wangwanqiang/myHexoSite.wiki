# Compile use MSBuild 

1. Compile one target

> msbuild xxx.sln /target:aaa

aaa is a target name in xxx.sln.

2. Compile two target

> msbuild xxx.sln /target:Build1;Build2

多个目标之间用分号隔开。

