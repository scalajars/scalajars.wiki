# Deploying to scalajars.org

Firstly, add sbt [sbt-pgp](https://github.com/sbt/sbt-pgp) plugin:

```scala
addSbtPlugin("com.jsereth" % "sbt-pgp" % "1.0.0")
```

Then, in your `build.sbt`:

```scala
organization := "org.scalajars"

publishTo := Some("scalajars" at "http://scalajars.org/repo")
```

In order to publish jars, add your credentials in '~/.sbt/0.13/credentials.sbt`:
```scala
credentials += Credentials(
 "clojars",
 "10.0.25.226",
 "sre",
 "poihon"
)
```