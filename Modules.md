# Modules
Modules are extension of PJGL either external or internal. User must specify which module to use in order to create module extend PJGLModule.
To use module do:
```java
PJGL.useModule(MyModule::new); // must be factory
```

## Creating module
```java
public class PrintFPSModule extends PJGLModule {
    public PrintFPSModule(PJGLCore core) {
        super(core);
    }

    @Override
    public void registerAll() {
        // I just need onLoad
        PJGLEvents.GL_LOAD_EVENT.listen(this::onLoad);
    }

    @Override
    public void onInit() {

    }

    @Override
    public void onLoad() {
        PJGLRegistries.GAME_OBJECT_MANAGER_REGISTRY.get(GameObject.class).add(new UpdateReceiver() {
            long lastTime;

            @Override
            public void update(long delta) {
                if (lastTime + 1000L <= System.currentTimeMillis()) {
                    System.out.println("FPS: " + core.lastFPS);
                    lastTime = System.currentTimeMillis();
                }
            }
        });
    }

    @Override
    public void onExit(OperationInterceptor closeOperationInterceptor) {

    }

    @Override
    public Identifier getIdentifier() {
        return new Identifier("pjgl_debug", "print_fps");
    }
}

```

This is an example of module actually present in the project. As you may note I ovverridden registerAll in order to save resources. That can also be done with GameApplications. Module must always have identifier, because it can be requested using registry - in order to access it anywhere. Your module class should have all the utility methods, that your module provides. In this case there're none, this just prints last recorded frame rate every second. Modules have access to the core.