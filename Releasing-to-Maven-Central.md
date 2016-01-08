##Release to Nexus
Follow the steps here:http://www.scala-sbt.org/0.13/docs/Using-Sonatype.html
 - Create the ~/.sbt/0.13/sonatype.sbt

`  credentials += Credentials("Sonatype Nexus Repository Manager",`
                           `"oss.sonatype.org",`
                           `"USER",`
                           `"PASSWD")`
- Create the ~/.sbt/0.13/plugins/gpg.sbt
`addSbtPlugin("com.typesafe.sbt" % "sbt-pgp" % "0.8")`
- After typing sbt in the opensmiles directory, type `publishSigned`

That's it :)
##Release to Maven Central
After releasing to Nexus follow the steps here:http://central.sonatype.org/pages/releasing-the-deployment.html


