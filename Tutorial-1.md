# Tutorial 1 - Showing a window.

In this tutorial you'll learn how to show a blank window.

First, you'll need to derive a class from the `ChronoGame` class and  
implement the abstract methods for drawing and updating:
```C#
public class MyGame : ChronoGame
{
   // Constructor
   public MyGame () : base (title: "My awesome game") {
      // Nothing here right now
   }

   public override void OnLoad (EventArgs e) {
      base.OnLoad (e);
      
      // You can load your assets here
   }
   
   public override void OnRenderFrame (FrameEventArgs e) {

      // Clear the screen
      this.Clear ();
      
      // Swap the front and the back buffer to present
      // the changes to the viewer
      this.SwapBuffers ();
   }
}
```

Now you just need to run the game in your main method:
```c#
public class Program {
   public static void Main (string[] args) {
      var game = new MyGame ();
      game.Run ();
   }
}
```

Press F5 to run your code and see your first window show up!

## A more in-depth explanation
The constructor will create a window with a default resolution of 800x600 and the specified title.

The `OnLoad` function is called once when your game starts.  
You can load your assets here, and do more stuff that should be done before the game starts.

The `OnRenderFrame` method gets called continuously.  
`this.Clear ()` clears the buffer and `this.SwapBuffers ()` swaps the front buffer with the back buffer to present the changes to the screen.