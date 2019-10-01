Aspect execution order should be considered when custom aspects are used together with the provided ones. This can be done through a coordination aspect as follows:

```java
package coordination;

public aspect CoordinationAspect {
	declare precedence: coordination.FirstAspect, coordination.SecondAsp*;
}
```