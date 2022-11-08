# How it works

Rendering is handled by `AbstractGameObjectRenderer`. Position system is handled by shader. For reference look into `AbstractGameObjectRenderer.SimpleGameObjectRenderer`. The whole system is running on OpenGL.

# Modifying default rendering settings

Settings are held in RendererInfo and can be supplied directly to PJGL using `PJGL#setRendererInfo`
```java
record RendererInfo(AbstractGameObjectRenderer renderer, Shader defaultShader, int matrixScale)
```
You can also provide your own camera using the `PJGL#useCamera`. This is how camera class looks:
```java
public abstract class Camera {  
  private Vector3f position;  
  
    public Camera(Vector3f position) {  
  this.position = position;  
    }  
  
  public void setPos(Vector3f pos) {  
  this.position = pos;  
    }  
  
  public void addPos(Vector3f pos) {  
  this.position.add(pos);  
    }  
  
  public Vector3f getPos() {  
  return position;  
    }  
  
  public abstract Matrix4f getProjection();  
}
```

The only thing needed for  rendering is the getProjection matrix. Here is implementation in ortographic camera. With projection being ortho2d vector.
```java
public Matrix4f getProjection() {  
    Matrix4f target = new Matrix4f();  
    Matrix4f pos = new Matrix4f().setTranslation(getPos());  
  
    target = projection.mul(pos, target);  
    return target;  
}
```