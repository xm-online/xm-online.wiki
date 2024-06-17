# Mini DI framework for LEP-s in XM

### @LepConstructor

Generate constructor that get `lepContext` as input parameters and assign all final fields or fields
marked with `@LepInject` annotation, that present in lepContext. <br>
Also, will be assigned fields that is "LepService". <br> 
LepService - class annotated by `LepConstructor` annotation or
has constructor that get exactly one parameter `lepContext` and annotated 
by `@LepInjectableService` annotation.
<br>

#### useLepFactory
if `true`, then LepService will be created
using `lepContext.lepServices.getInstance(ServiceClass)` <br>
if `false`, then LepService will be created using `new ServiceClass(lepContext)`
<br><br>
_Note: if class has constructor with exactly one lepContext parameter, then this constructor will be used,
and generated code will be places before existing constructor code._<br>

### Let`s look next example:

#### We have next lep context:
```groovy
@GroovyMap
public class TestLepContext extends BaseLepContext {
    public String stringWithValueFirst = "First";
    public String stringWithValueSecond = "Second";
    public SubClassOfLepContext subClassOfLepContext = new SubClassOfLepContext();
    public static class SubClassOfLepContext {
        public StringBuilder fieldInSubClass = new StringBuilder("valueFromLepSubClass");
    }
}

```

#### and next lep classes:
```groovy
@LepInjectableService
class LepServiceAnnotatedAsInjectable {
    LepServiceAnnotatedAsInjectable(def lepContext) {
        println('hello from constructor')
    }
}
```

```groovy
@LepConstructor
class LepServiceAnnotatedWithLepConstructor {
    LepServiceAnnotatedWithLepConstructor(def lepContext) {
        println('hello from constructor')
    }
}
```

```groovy
class LepServiceWithoutAnnotation {
    LepServiceWithoutAnnotation(def lepContext) {
        println('hello from constructor')
    }
}
```
<br>

#### In our example we write next lep class
```groovy
@LepConstructor(useLepFactory = true)
class TestLepService {
    private final BaseProceedingLep lep; // injected from lepContext, because final
    @LepInject
    private LepThreadHelper thread; // injected from lepContext, because @LepInject
    private final StringBuilder fieldInSubClass // injected from LepContext, because final, match by type
    
    private final String stringWithValueFirst; // injected "First" value from lepContext, because final, match by name 
    private final String stringWithValueSecond // injected "Second" value from lepContext, because final, match by name
    private final String mustBeFirstHere; // injected "First" value from lepContext, because final, guess by name
    private final String mustBeSecondHere; // injected "Second" value from lepContext, because final, guess by name
    private final String firstMeetString = "this value will be overridden"; // injected "First", because final, just first field with same type from lepContext
    @LepIgnoreInject
    private final String initedManually = "this value will not be overridden"; // not injected, because @LepIgnoreInject
    @LepIgnoreInject
    private final String notInited; // not injected, because @LepIgnoreInject
    private final Integer notPresentInLepContextNoAnnotationNeeded = 5; // not injected, because Integer not present in lepContext
    private static final String staticFieldIgnoredByLepConstructor = 'value'; // not injected, because static

    private final LepServiceAnnotatedAsInjectable lepServiceAnnotatedAsInjectable // will injected because @LepInjectableService
    private final LepServiceAnnotatedWithLepConstructor lepServiceAnnotatedWithLepConstructor // will injected because @LepConstructor
    private final LepServiceWithoutAnnotation lepServiceWithoutAnnotation // will not injected, no any annotation

}
```

This class during lep compilation will transform to:

```groovy
@LepConstructor(useLepFactory = true)
class TestLepService {
    private final BaseProceedingLep lep;
    @LepInject
    private LepThreadHelper thread;
    private final StringBuilder fieldInSubClass
    private final String stringWithValueFirst;
    private final String stringWithValueSecond
    private final String mustBeFirstHere;
    private final String mustBeSecondHere;
    private final String firstMeetString = "this value will be overridden";
    @LepIgnoreInject
    private final String initedManually = "this value will not be overridden";
    @LepIgnoreInject
    private final String notInited;
    private final Integer notPresentInLepContextNoAnnotationNeeded = 5;
    private static final String staticFieldIgnoredByLepConstructor = 'value';

    private final LepServiceAnnotatedAsInjectable lepServiceAnnotatedAsInjectable
    private final LepServiceAnnotatedWithLepConstructor lepServiceAnnotatedWithLepConstructor
    private final LepServiceWithoutAnnotation lepServiceWithoutAnnotation

    public TestLepService(def lepContext) {
        this.lep = lepContext.lep;
        this.thread = lepContext.thread;
        this.fieldInSubClass = lepContext.subClassOfLepContext.fieldInSubClass
        this.stringWithValueFirst = lepContext.stringWithValueFirst
        this.stringWithValueSecond = lepContext.stringWithValueSecond
        this.mustBeFirstHere = lepContext.stringWithValueFirst
        this.mustBeSecondHere = lepContext.stringWithValueSecond
        this.firstMeetString = lepContext.stringWithValueFirst
        this.lepServiceAnnotatedAsInjectable = lepContext.lepServices.getInstance(LepServiceAnnotatedAsInjectable.class);
        this.lepServiceAnnotatedWithLepConstructor = lepContext.lepServices.getInstance(LepServiceAnnotatedWithLepConstructor.class);
    }
}
```

![](https://raw.githubusercontent.com/xm-online/xm-online/master/assets/img/an1.gif)

### Annotation support generation code to existing constructor.
#### Supported 2 types of constructor:
#### 1 - no args constructor
#### 2 - constructor with exactly one argument, and name of argument HAVE TO be `lepContext` <br><br>

#### Example:
```groovy
@LepConstructor(useLepFactory = false)
class LepServiceAnnotatedWithLepConstructor {
    private final LepThreadHelper thread;
    LepServiceAnnotatedWithLepConstructor(def lepContext) {
        println('hello from constructor')
    }
}
```


This class during lep compilation will transform to:

```groovy
@LepConstructor(useLepFactory = false)
class LepServiceAnnotatedWithLepConstructor {
    private final LepThreadHelper thread;
    LepServiceAnnotatedWithLepConstructor(def lepContext) {
        this.thread = lepContext.thread;
        
        println('hello from constructor')
    }
}
```


![](https://raw.githubusercontent.com/xm-online/xm-online/master/assets/img/an2.gif)
