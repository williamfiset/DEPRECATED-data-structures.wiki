# Contributing

This repository is contribution friendly :smiley:. If you're a data structures enthusiast (like me!) and want to add or improve a data structure your contribution is welcome! Please be sure to include tests :kissing_heart:

# For developers

This project uses [Gradle](https://gradle.org/) as a build system (and testing). Make sure you have [Java 8+ SDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) installed and the gradle command-line tool. Run the build command to make sure you don't get any errors:

```bash
Algorithms$ gradle build
```

### Adding a new data structure

The procedure to add a new data structure named **Foo** is the following:

1) Create a new folder called Foo in **com/williamfiset/datastructures/Foo**
2) Add the data structure implementation for Foo in **com/williamfiset/datastrutures/Foo/Foo.java**
3) Add tests for Foo in **javatests/com/williamfiset/datastrutures/Foo/FooTest.java** :kissing_heart:
4) Edit the **build.gradle** file and add Foo to the project.
5) Run ```gradle goJF``` to format your Java code.
6) Send pull request for review :open_mouth:

### Testing

This repository places a large emphasis on good testing practice to ensure that published data structures are bug free and high quality. Testing is done using a combinations of frameworks including: [JUnit](http://junit.org/junit4/), [Mockito](http://site.mockito.org/) and the [Google Truth](http://google.github.io/truth) framework, but mostly JUnit.

When developing you likely do not want to run all tests but only a subset of them. For example, if you want to run the LinkedListTest.java file under [javatests/com/williamfiset/datastructures/linkedlist/LinkedListTest.java](https://github.com/williamfiset/data-structures/tree/master/javatests/com/williamfiset/datastructures/linkedlist/LinkedListTest.java) you can execute:
```bash
data-structures$ gradle test --tests "javatests.com.williamfiset.datastructures.linkedlist.LinkedListTest"
```
Sometimes there are many test files for one data structure. One example is the :evergreen_tree:FenwickTree:evergreen_tree: which currently has two test files: [FenwickTreeRangeQueryPointUpdateTest.java](https://github.com/williamfiset/data-structures/tree/master/javatests/com/williamfiset/datastructures/fenwicktree/FenwickTreeRangeQueryPointUpdateTest.java) and [FenwickTreeRangeUpdatePointQueryTest.java](https://github.com/williamfiset/data-structures/tree/master/javatests/com/williamfiset/datastructures/fenwicktree/FenwickTreeRangeUpdatePointQueryTest.java), in which case you can specify a glob expression to capture all the appropriate test files:
```bash
gradle test --tests "javatests.com.williamfiset.datastructures.fenwicktree.FenwickTree*Test"
```
