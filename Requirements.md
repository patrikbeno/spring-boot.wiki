Spring Boot Launcher is provided as a standalone module. This may or may not get integrated into main Spring Boot code base. However, while it is usable as is, it requires a few modifications to the Spring Boot code base so that the artifacts built by Spring Boot can be processed by the Launcher.

These updates are broken into several small contributions submitted as pull requests.

This page provides overview for all of them. The goal is to provide single consolidated information that puts individual isolated pull requests in a wider context.

## Fix NONE layout

https://github.com/patrikbeno/spring-boot/tree/fix-none-layout

Existing NONE Spring Boot layout is an extension of JAR layout and as such it includes all the dependencies in lib/ folder. This is wrong. NONE layout should be empty. Nothing. Void. At most, some metadata might be provided.

Relation to Spring Boot Launcher? Launcher needs non-executable layout with no launcher class and no embedded libraries. Hence, instead of creating another redundant layout, how about fixing the existing NONE?

## Plugins: support for overriding layout-provided launcher class

https://github.com/patrikbeno/spring-boot/commits/plugins

Spring Boot plugins update applications manifest and move Main-Class attribute into Start-Class, recognized by the Spring Boot Loader. Main-Class attribute is populated with launcher class name, declared by layout.

The problem is, you might need to customize default launcher behavior, but the plugins do not provide any means.

This, in particular, is the case of Spring Boot Launcher, which gave up on its own dedicated layout but needs to customize default launcher.

## Spring-Boot-Dependencies

https://github.com/patrikbeno/spring-boot/tree/repackager-manifest-dependencies

This modifies both Maven and Gradle plugins so that they populate Spring-Boot-Dependencies manifest attribute with list of Maven artifact dependencies. These few tens or hundreds characters can be considered a valuable dependency information stored within each artifact, or they can be utilized by dependency management tools like Spring Boot Launcher.

## Spring Boot Launcher

https://github.com/patrikbeno/spring-boot/tree/launcher

Main code. It requires artifacts with properly populated `Spring-Boot-Dependencies` manifest attribute (provided by plugins), simple NONE layout with no embedded dependencies. Also, to build launcher itself, ability to customize launcher class is required.

