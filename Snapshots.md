# Snapshots</br>

![Maven metadata URL](https://img.shields.io/maven-metadata/v?color=yellow&label=latest&metadataUrl=https%3A%2F%2Foss.sonatype.org%2Fcontent%2Frepositories%2Fsnapshots%2Finfo%2Ftomfi%2Fhebcal%2Fhebcal-api%2Fmaven-metadata.xml&versionSuffix=SNAPSHOT)

Snapshots are deployed to `OSSRH`:

```xml
<repository>
  <id>snapshots-repo</id>
  <url>https://oss.sonatype.org/content/repositories/snapshots</url>
  <releases>
    <enabled>false</enabled>
  </releases>
  <snapshots>
    <enabled>true</enabled>
  </snapshots>
</repository>
```