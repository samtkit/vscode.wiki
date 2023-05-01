A SAMT language server started by the VS Code extension can be debugged by following these steps:

1. Clone the samtkit/core repository and open it in IntelliJ IDEA
2. Build the language server by running `./gradlew :language-server:assemble`
3. Clone the samtkit/vscode repository and open it in VS Code
4. Start the extension with the "Run Extension" launch configuration
   
   <img height="300" src="https://user-images.githubusercontent.com/18013884/235453007-a67d9049-d4f2-43e7-8681-5c50555f0f5f.png">
5. Open Settings and set the SAMT server option to the path of the JAR you built in step 2
   ![grafik](https://user-images.githubusercontent.com/18013884/235461244-1f5fd803-1add-4961-87fa-e664ebbf4109.png)
6. Check that the language server has started in the Output panel
   ![grafik](https://user-images.githubusercontent.com/18013884/235460509-47e12c51-2638-4a09-8dd5-3cfe5938617a.png)
   If the highlighted line is missing, check if TCP port 5005 is used by something else
7. Start the "Language Server Debug" configuration in IntelliJ IDEA
   ![grafik](https://user-images.githubusercontent.com/18013884/235461903-8039d6c7-c448-4ba8-9aaf-653d57789def.png)

   Now your debug console should look like this:
   ![grafik](https://user-images.githubusercontent.com/18013884/235462352-aa9debae-afb5-41de-8286-2b88e18b31cf.png)
   Now, if you set a breakpoint in an endpoint method and trigger that action in VS Code the debugger should open
8. If you changed the language server repeat step 2 and use the "SAMT: Restart SAMT Server" command via the command palette in VS Code
   ![grafik](https://user-images.githubusercontent.com/18013884/235463300-ef26a89e-eaa5-4b6a-ac40-79f1c65c814b.png)
