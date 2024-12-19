Java is a high-level, object-oriented, and platform-independent programming language. It was developed by Sun Microsystems (now owned by Oracle) and released in 1995. Java is widely used for developing web, desktop, mobile, and enterprise applications.

# Steps to setup environment.
Step 1: Download and Install the JDK
Download JDK:

Go to the official [Oracle JDK download page](https://www.oracle.com/java/technologies/downloads/).
Download the latest JDK version for your OS (Windows, macOS, or Linux).
Install JDK:

Run the installer and follow the prompts.
Note the installation path (e.g., C:\Program Files\Java\jdk-XX.X.X).
Step 2: Set Up Environment Variables (for Windows)
Open Environment Variables:

Right-click on This PC or My Computer → Select Properties.
Click Advanced system settings → Click Environment Variables.
Set JAVA_HOME:

Click New under "System variables."
Variable name: JAVA_HOME
Variable value: Path to JDK installation (e.g., C:\Program Files\Java\jdk-XX.X.X).
Update Path Variable:

Find the Path variable in "System variables."
Click Edit → Add %JAVA_HOME%\bin to the list.
Verify Installation:

Open Command Prompt or PowerShell.
Type:
bash
Copy code
java -version
You should see the installed version of Java.
Step 3: Install an IDE
Here are a few popular IDEs for Java development:

IntelliJ IDEA (Recommended)

Download from [IntelliJ IDEA](https://www.jetbrains.com/idea/download/).
Install and open the IDE.
Create a new Java Project.
Eclipse IDE

Download from Eclipse.
Install and open the IDE.
Create a new Java Project.
Visual Studio Code

Download from [VS Code](https://code.visualstudio.com/).
Install the Java Extension Pack from the VS Code marketplace.
Step 4: Write and Run a Simple Java Program
Open your IDE (IntelliJ, Eclipse, or VS Code).

Create a new Java Project.

Create a new Java Class (like HelloWorld.java).

Add the following code:

java
Copy code
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
Run the Program:

In IntelliJ, click Run (Shift + F10).
In Eclipse, click Run (Ctrl + F11).
In VS Code, click Run (F5) or use the terminal command:
bash
Copy code
javac HelloWorld.java
java HelloWorld
Step 5: Troubleshooting
"java not recognized": Ensure %JAVA_HOME%\bin is correctly set in the Path variable.
JDK not found: Make sure you downloaded and installed the correct version for your system.
Restart system: Sometimes, changes to environment variables require a restart.