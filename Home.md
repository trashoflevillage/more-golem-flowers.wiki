# Setup

To use Biome Golems as a dependency for your mod, add the following to your `build.gradle`:
```
repositories {
	maven {
		name = "Modrinth"
		url = "https://api.modrinth.com/maven"
		content {
			includeGroup "maven.modrinth"
		}
	}
}


dependencies {
	modImplementation "maven.modrinth:biome-golems:${project.biomegolems_version}"
}
```

Then add the following to your `gradle.properties`:
```
biomegolems_version = // MOD VERSION AS IT APPEARS ON MODRINTH... (example: 1.3)
```
