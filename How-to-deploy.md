# Deploying to scalajars.org

Firstly, add sbt [sbt-pgp](https://github.com/sbt/sbt-pgp) plugin.

Then, in your `build.sbt`:

```scala
organization := "org.scalajars"

publishTo := Some("scalajars" at "http://scalajars.org/repo")
```
