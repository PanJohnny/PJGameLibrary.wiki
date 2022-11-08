# About

GameObject managers are registered in `PJGLRegistries#GAME_OBJECT_MANAGER_REGISTRY` before the load. That means that they need to be registered in init. By default if none are registered one universal is used for all retrievable with `PJGLRegistries.GAME_OBJECT_MANAGER_REGISTRY.get(GameObject.class)`. The idea behind manager registry is to manage different kind of objects separetly if you need that.

# Example manager

This one is provided by the library as `AbstractGameObjectManager.SimpleGameObjectManager `
```java
    public static class SimpleGameObjectManager extends AbstractGameObjectManager<GameObject> {
        @Override
        public void renderObjects(Matrix4f world, Camera camera, Shader shader, AbstractGameObjectRenderer recommendedRenderer) {
            var objects = getObjects();
            for (GameObject object : objects) {
                recommendedRenderer.renderObject(object, world, camera, shader);
            }
        }

        @Override
        public void updateObjects(long deltaTime) {
            var objects = getObjects();
            for (GameObject object : objects) {
                object.update(deltaTime);
            }
        }
    }
```