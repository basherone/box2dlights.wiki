This needs to be added to your project for integrating box2dlights

In ApplicationListener#create:

    rayHandler = new RayHandler(world);

You can disable shadows with:

    rayHandler.setShadows(false);

This creates a new white point light.

    new PointLight(rayHandler, RAYS_NUM, new Color(1,1,1,1), lightDistance, x, y);

In your render() loop after everything is drawn that you want to be lit:
 
    rayHandler.setCombinedMatrix(camera.combined);
    rayHandler.updateAndRender();

Remember to dispose():

    rayHandler.dispose();

For more details, check out this [example](https://github.com/libgdx/box2dlights/blob/master/test/tests/Box2dLightTest.java).