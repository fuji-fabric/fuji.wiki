# Development
This mod is written on linux environment, but there are no native-method calls, so you can compile it on any platform.

## Setup the development environment

Clone the source:
```shell
$ git clone https://github.com/SakuraWald/fuji-fabric.git
```
Change the working-directory:
```shell
$ cd fuji-fabric
```
Compile the source:
```shell
$ ./gradlew build
```

## Package organization
All the packages are ordered `by feature` at first, and `by role` at second.

> See also: [Package by feature, not layer](http://www.javapractices.com/topic/TopicAction.do?Id=205)


For example, you will see the structure like:
```
- A module
-- gui

- B module
-- gui
```

instead of 
```
- gui
-- gui for a module
-- gui for b module
```

If some of the components inside `gui` package are common enough, then you can put these components into `common.gui` package.

