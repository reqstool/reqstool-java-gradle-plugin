# reqstool-java-gradle-plugin

[![Commit Activity](https://img.shields.io/github/commit-activity/m/reqstool/reqstool-java-gradle-plugin?label=commits&style=for-the-badge)](https://github.com/reqstool/reqstool-java-gradle-plugin/pulse)
[![GitHub Issues](https://img.shields.io/github/issues/reqstool/reqstool-java-gradle-plugin?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-java-gradle-plugin/issues)
[![License](https://img.shields.io/github/license/reqstool/reqstool-java-gradle-plugin?style=for-the-badge&logo=opensourceinitiative)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/reqstool/reqstool-java-gradle-plugin/build.yml?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-java-gradle-plugin/actions/workflows/build.yml)

Requirements traceability for developers and AI agents, from requirement to code to passing test.

reqstool-java-gradle-plugin packages the annotations, dataset and test results of a Gradle project into a ZIP artifact that [reqstool](https://reqstool.github.io/reqstool-client/) analyzes.

## Install

Requires JDK 25 or later and Gradle 9.1 or later.

Add the plugin and the [Java annotations and annotation processor](https://reqstool.github.io/reqstool-java-annotations/installation.html) to your `build.gradle`:

```groovy
plugins {
    id 'java'
    id 'io.github.reqstool.gradle-plugin' version 'VERSION'
}

dependencies {
    implementation 'io.github.reqstool:reqstool-java-annotations:VERSION'
    annotationProcessor 'io.github.reqstool:reqstool-java-annotations:VERSION'
    testImplementation 'io.github.reqstool:reqstool-java-annotations:VERSION'
    testAnnotationProcessor 'io.github.reqstool:reqstool-java-annotations:VERSION'
}

requirementsTool {
    datasetPath = file('docs/reqstool')
}
```

Replace `VERSION` in the plugin line with the latest plugin release: [![Gradle Plugin Portal](https://img.shields.io/gradle-plugin-portal/v/io.github.reqstool.gradle-plugin)](https://plugins.gradle.org/plugin/io.github.reqstool.gradle-plugin)

Replace `VERSION` in the dependencies with the latest annotations release: [![Maven Central](https://img.shields.io/maven-central/v/io.github.reqstool/reqstool-java-annotations)](https://central.sonatype.com/artifact/io.github.reqstool/reqstool-java-annotations)

## Example

Put your `requirements.yml` in `docs/reqstool`, then build and check the artifact.
The ZIP is named `<project name>-<version>-reqstool.zip`, so replace `my-project-1.0.0` in both commands with your project's name and version:

```bash
./gradlew build
unzip -q build/reqstool/my-project-1.0.0-reqstool.zip -d build/reqstool/unpacked
reqstool status local -p build/reqstool/unpacked/my-project-1.0.0-reqstool
```

## Documentation

The [reqstool-java-gradle-plugin documentation](https://reqstool.github.io/reqstool-java-gradle-plugin/) covers installation, usage and every configuration property.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
