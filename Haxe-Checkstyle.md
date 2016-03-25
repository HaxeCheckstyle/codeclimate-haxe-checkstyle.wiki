**[Haxe Checkstyle](https://github.com/HaxeCheckstyle/haxe-checkstyle)** is a static analysis tool to help developers write Haxe code that adheres to a coding standard.

**Language**: Haxe

**Checks**: 61

**Categories**: Style, Complexity, Clarity, Duplication, Bug Risk

**Haxe Checkstyle Version**: 2.1.0

### Enable the Engine

***

To enable Haxe Checkstyle analysis, add the following to your `.codeclimate.yml configuration` file:

```yml
engines:
 haxe-checkstyle:
    enabled: true
ratings:
  paths:
    - "**.hx"
```

You can also enable the engine via the CLI with `codeclimate engines:enable haxe-checkstyle`. This will create a default configuration file for you if you don’t already have one.

More information about the CLI is available in the README here: [https://github.com/codeclimate/codeclimate](https://github.com/codeclimate/codeclimate)

### Configure the Engine

***

Configuration documentation is available here: [http://haxecheckstyle.github.io/docs/haxe-checkstyle/setup.html#rules](http://haxecheckstyle.github.io/docs/haxe-checkstyle/setup.html#rules)

### Understand the Engine

***

For more information about all the checks available and their configuration options, Please check out documentation here: [http://haxecheckstyle.github.io/docs](http://haxecheckstyle.github.io/docs)