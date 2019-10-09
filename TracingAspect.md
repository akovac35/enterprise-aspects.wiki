The `TracingAspect` is designed for aspect extension based tracing concern implementation.

Where logging provides an overview to a discrete, event-triggered log, tracing encompasses a much wider, continuous view of an application. The goal of tracing is to follow program's flow and data progression.

Main aspect design features are:

 * one statically instantiated named logger instance per class, used directly and without list or array search,
 * entry/return trace with included input parameters and return value,
 * minimal performance impact when tracing is not enabled,
 * minimal development effort to support tracing in custom code.

To enable entry/return and other type of tracing in custom code, extend this aspect as follows:

```java
import com.github.akovac35.enterprise.aspects.tracing.TracingAspect;

import com.github.akovac35.enterprise.aspects.common.DefaultLogger;
import com.github.akovac35.enterprise.aspects.common.DefaultStringifier;
import com.github.akovac35.enterprise.aspects.common.ILogger;
...
public aspect TracingAspectImpl extends TracingAspect pertypewithin(com.github.akovac35.enterprise.aspects.tracing.test..*) {

	public pointcut traceableCode(): 
		within(com.github.akovac35.enterprise.aspects.tracing.test..*) &&
		!within(com.github.akovac35.enterprise.aspects.tracing.test.TracingAspectImplTest+);
	
	/* Optionally define custom logger
	@Override
	protected ILogger getLogger(String name) {
		return new DefaultLogger(name);
	}
	*/
	
	/* Optionally define custom stringifier
	@Override
	protected String stringify(Object o) {
		return DefaultStringifier.stringify(o);
	}
	*/
}
```
Define the `traceableCode` pointcut value as per example to include packages, classes or methods to be included or excluded for entry/return tracing. The aspect already contains the necessary filters to include constructors and static initializers and exclude internal and common code (`toString`, `getClass`, ...).

For in-method tracing, use `TracingHelper`, for example:
```java
import com.github.akovac35.enterprise.aspects.tracing.TracingHelper;
...
TracingHelper.fine("Doing something.");

// TracingAspect will stringify any object internally if tracing is enabled,
// so there is no need to convert testObject to string in advance
TracingHelper.fine("Doing something.", testObject, correlationString);
```
The following `java.util.logging.Level` equivalent logging levels are available:
* `TracingHelper.severe|warning|info`,
* `TracingHelper.fine` - FINE logging level is generally used for debugging when enabling higher logging levels would be prohibitive,
* `TracingHelper.finer` - FINER logging level is generally used for printing method entry/return, input parameters and return value,
* `TracingHelper.finest` - FINEST logging level is generally used for debugging.

Calls to `TracingHelper` are replaced with named logger invocation. Trace example:

```
[9/3/19 17:43:07:391 CEST] 00000484 samples.web.RestServices              > <clinit> ENTRY
[9/3/19 17:43:07:392 CEST] 00000484 samples.web.RestServices              < <clinit> RETURN
[9/3/19 17:43:07:393 CEST] 00000484 samples.web.RestServices              > <init> ENTRY
[9/3/19 17:43:07:394 CEST] 00000484 samples.web.RestServices              < <init> RETURN
[9/3/19 17:43:07:412 CEST] 00000484 samples.web.rest.BusinessLogicService > <clinit> ENTRY
[9/3/19 17:43:07:412 CEST] 00000484 samples.web.rest.BusinessLogicService < <clinit> RETURN
[9/3/19 17:43:07:412 CEST] 00000484 samples.web.rest.BusinessLogicService > <init> ENTRY
[9/3/19 17:43:07:412 CEST] 00000484 samples.web.rest.BusinessLogicService < <init> RETURN
[9/3/19 17:43:07:416 CEST] 00000484 samples.web.rest.BusinessLogicService > getBusinessObject ENTRY
[9/3/19 17:43:07:417 CEST] 00000484 samples.web.rest.BusinessLogicService 1 Doing something.
[9/3/19 17:43:07:517 CEST] 00000484 samples.web.rest.BusinessLogicService < getBusinessObject RETURN {"firstName":"Test","lastName":"Object"}
```
Use the `@NoTrace` annotation to exclude methods and types from the entry/return tracing.

```java
import com.github.akovac35.enterprise.aspects.tracing.NoTrace;
...
	@NoTrace
	public void pestControl() {
	}
```

```java
import com.github.akovac35.enterprise.aspects.tracing.NoTrace;
@NoTrace
public class MyPest() {
}
```

By default, new aspects use `DefaultLogger`, based on `java.util.logging.Loger`, and `DefaultStringifier`, based on `com.google.gson.Gson` JSON library, to stringify and log Java objects. `Gson` was selected as the default stringifier because it does not conflict with existing Java EE JSONP and JSONB server implementations while being well tested, stable and performant to cover the requirements.

Concrete aspect implementations may override the defaults.
### Example trace specification for the DefaultLogger
A simple example is `*=info:samples.*=all` or `*=info:samples.*=finer`.

### Performance impact
Performance impact when tracing is not enabled is limited to testing whether tracing is enabled. Be aware that calls to  the `TracingHelper` should never perform any parameter processing ahead of the actual call without first testing if tracing is enabled. Below is a safe pattern when this is necessary:

```java
if(TracingHelper.isFineEnabled()) {
	// Perform processing of testObject and correlationString
	...
	TracingHelper.fine("Doing something.", testObject, correlationString);
}
```