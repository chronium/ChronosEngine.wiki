# Tutorial 1 - Showing a window.

```C#
public class Tutorial1: ChronoGame {
	public Tutorial1() : base("Tutorial 1 - First window") { }

	public override void OnLoad(EventArgs e) {
		base.OnLoad(e);
	}

	public override void OnRenderFrame(FrameEventArgs e) {
		this.Clear();
		this.SwapBuffers();
	}
}
```

This will create a window with the resolution of 800x600 and the title of "Tutorial 1 - First window".
In the `OnLoad` function we need to call the base function, it will set the frame up for drawing.
To clear the window and redraw it, we need to call `this.Clear();`, `this.SwapBuffers();` inside the `OnRenderFrame` function.

These are the basics for creating a simple window.

Now, displaying the window. To do that, in your main function you need to make a new instance of the game class and call the `Run()` function.

Example:
```c#
class Program {
	static void Main(string[] args) {
		new Tutorial1().Run();
	}
}
```