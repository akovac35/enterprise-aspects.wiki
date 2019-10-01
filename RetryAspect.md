The `RetryAspect` is designed for aspect extension based retry concern implementation. First provide a concrete `RetryAspect` implementation as follows:

```java
import com.github.akovac35.enterprise.aspects.common.DefaultLogger;
import com.github.akovac35.enterprise.aspects.common.ILogger;
import com.github.akovac35.enterprise.aspects.retry.RetryAspect;
...
public aspect RetryAspectImpl extends RetryAspect {
	/* Optionally define custom logger
	@Override
	protected ILogger getLogger() {
		return new DefaultLogger(this.getClass().getName());
	}
	*/
}
```

To enable method retry on the same thread, annotate a method with the `Retry` annotation:

```java
import com.github.akovac35.enterprise.aspects.common.DefaultLogger;
import com.github.akovac35.enterprise.aspects.common.ILogger;
import com.github.akovac35.enterprise.aspects.retry.Retry;
...
	@Retry(maxRetries = 3)
	// also @Retry(maxRetries = 3, delayMilliseconds = 500)
	public boolean fail() throws Exception {
		count++;
		if(count < 3) {
			throw new Exception("Failing as designed.");
		}
		
		return false;
	}
```

**Note: the annotated method must be defined with the `throws Exception` declaration.**

Exceptions will be logged as warnings and exception thrown during the last retry will also be re-thrown.
