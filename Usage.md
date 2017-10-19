# Launch a simple application

The heart of the framework is the class [Play](https://github.com/KazeJiyu/playfx/blob/master/src/main/java/fr/kazejiyu/playfx/Play.java). It's usage is pretty close to the standard JavaFX's API ; here is a sample of a simple application :

```java
public class Launcher extends Application {
	
  @Override
  public void start(Stage primaryStage) throws IOException {	
    // Initialize the play
    Play play = new Play(primaryStage);

    // Prepare a new scene and call it "firstView". It is semantically equal to FXMLLoader.load
    play.prepare("firstView", MyController.class.getResource("my.fxml"));

    // Put the scene "firstView" on the stage. It is semantically equal to stage.setScene
    play.setScene("firstView");

    // Finally, let the show begin ! It is semantically equal to stage.show
    play.start();
  }

  public static void main(String[] args) {
    launch(args);
  }
}
```

# Go to another scene

The methods `prepare` and `setScene` can also be used to get from one scene to another.

For example, a second scene can be shown by a controller with the following code : 

```java
    ...
    play.prepare("secondView", SecondViewController.class.getResource("secondView.fxml"));
    play.setScene("secondView");
    ...
```