# Register a command
write a class.(Use this [file](https://github.com/Propromp/ProfessionalCommandFramework/blob/master/example/src/main/kotlin/net/propromp/pcf/example/TestCommand.kt) as an example)
```Java
@CommandName("example")//Name of the command
public class ExampleCommand {
  ...
}
```
register to a manager.
```Java
CommandManager commandManager = new CommandManager(this);
AnnotationManager annotationManager = new AnnotationManager(commandManager);
annotationManager.register(ExampleCommand.class);
```