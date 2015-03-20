# Deploying to scalajars.org

Firstly, add sbt [sbt-pgp](https://github.com/sbt/sbt-pgp) plugin to `project/plugins.sbt`:

```scala
addSbtPlugin("com.jsuereth" % "sbt-pgp" % "1.0.0")
```

Then, in your `build.sbt`:

```scala
publishTo := Some("scalajars" at "http://scalajars.org/repo")
```

In order to publish jars, add your credentials in '~/.sbt/0.13/credentials.sbt`:
```scala
credentials += Credentials(
 "scalajars",
 "scalajars.org",
 "login",
 "pwd"
)
```

To sign your jars, follow those instructions: http://www.scala-sbt.org/sbt-pgp/usage.html.

Once you have your key pair, export your public key:
`gpg --armor --export <your key name>`

Then, paste it to your scalajars profile.

Now, you are able to publish artifacts using the command `publishedSigned` in the sbt shell.