# Miner's Adventure

## Building the game

To build the game and generate a .jar file, please run the following command from a terminal window:

> Please ensure you are currently in the `miner-adventure` directory

```
$ mvn clean package -DskipTests
```

This will generate a .jar file at the following path:

```
miner-adventure\target\Miner's Adventure.jar
```

## Running the game

To run the game, execute the following command from a terminal window:

> Please ensure you are currently in the `miner-adventure` directory

```
$ java -jar "target/Miner's Adventure.jar"
```

## Testing the game

To test the game, please run the following command:

```
$ mvn clean jacoco:prepare-agent install jacoco:report
```

This will run the suite of tests, as well as generate a code coverage report in the following folder:

```
miner-adventure\target\site\jacoco\index.html
```

## Generate Javadocs

To generate Javadocs, run the following:

```
$ mvn site
```

This generates the Javadocs in the following location:

```
miner-adventure\target\site\apidocs\index.html
```

## Clean

Use the following command to delete previously generated classes:

```
$ mvn clean
```

## Screenshots

![Title screen](res/demo/title-screen.png)

![Gameplay](res/demo/gameplay.png)


