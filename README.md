Welcome to the IMS Explorer Github repository. This repository provides you information for the new IMS Explorer for VS Code offering. You can find announcements of the latest updates as well as to provide feedback, submit questions, polls, request for enhancements and files issues.

# IBM IMS® Explorer for VS Code

**IMS Explorer for VS Code provides modern development practices and simplifies complex IMS development tasks using Visual Studio Code.**

Designed for application developers, database administrators, and system programmers, IMS Explorer for VS Code provides built-in features to access IMS inside Visual Studio Code IDE. By combining multiple activities into one environment, IMS Explorer for VS Code promotes modern development practices and simplifies complex IMS development tasks. IMS Explorer for VS Code 1.3.0 supports the following actions:

- Create, import, and manage projects, and create and edit IMS connection profiles in your Zowe team configuration.
- Connect to IMS Catalog and browse IMS databases.
- View PSB, DBD, DDL sources, segments and fields of your database.
- Visualize DBDs and PSBs for IMS database connections and IMS projects.
- Access IMS data with SQL queries.
- Execute IMS Type 1 and Type 2 commands, and view command output and history.
- Edit, add, move, and delete DBD segment fields within IMS projects.
- Compare a project DBD with the IMS catalog and generate `ALTER` DDL for the differences.
- Use a local IMS Explorer project as the metadata source for an IMS connection profile.
- Share host, port, SSL settings, and credentials across connections with `ims-base` and nested profiles.
- Connect to IMS databases that use multi-factor authentication (MFA).
- Use advanced search to find referenced DBDs and PSBs from the table views.
- Run unit tests for IMS COBOL online transactions (MPPs).

See [Capabilities](#capabilities) below for more details.

View [full documentation](http://ibm.biz/ims-explorer-vscode-doc) and additional information in the [IMS Explorer Github repository](https://github.com/IBM/ims-explorer-about). Engage in the [community forum](https://github.com/IBM/ims-explorer-about/discussions) for announcements of latest updates, provide feedback, submit questions, polls or request for ideas.

## Table of contents

- [License](#license)
- [Prerequisites](#prerequisites)
- [Installing](#installing)
- [Extension settings](#extension-settings)
- [Configuring Java](#configuring-java)
- [Configuring Zowe team configuration and IMS projects](#configuring-zowe-team-configuration-and-ims-projects)
- [Capabilities](#capabilities)
- [Testing IMS transactions](#testing-ims-transactions)
- [Support](#support)

## License

- The license for the files managed in this repository, which may consist of files for issues, discussion items and education collaterals is in the file LICENSE.
- The license and notices files for the IMS Explorer for VS Code offering can be found in the product-licenses folder.

## Prerequisites

Review the [IMS Explorer for VS Code License Agreement](https://github.com/IBM/ims-explorer-about/raw/main/product-licenses/LICENSE.txt) and [Third Party Notices](https://github.com/IBM/ims-explorer-about/raw/main/product-licenses/NOTICES.txt) before downloading.

The following software requirements must be met to run IMS Explorer for VS Code.

- Microsoft VS Code version 1.102.3 or later.

<!-- We recommend using always the latest VS Code version available. If you do not have VS Code installed we recommend using the [Visual Studio Code for Java Installer](https://code.visualstudio.com/docs/languages/java#_install-visual-studio-code-for-java) provided by Microsoft as it automatically downloads and installs a Java SDK together with VS Code. (See, but skip the next bullet for the Java dependency, if you use this option.) -->

- Java SDK or JRE version 21 or later - 64 bit: The language servers included in this extension are implemented in Java, and require a 64-bit Java SDK or Runtime in order to start successfully. Examples of supported Java runtimes include the following:
  - Version 21 of [IBM's Semeru Runtime](https://developer.ibm.com/languages/java/semeru-runtimes/) that can be [downloaded here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
  - [Oracle Java 21](https://www.oracle.com/java/technologies/downloads/#java21).
  - [OpenJDK](https://adoptium.net/temurin/releases?version=21&os=any&arch=any).
  - Newer versions of Java should also work, but IMS Explorer for VS Code is developed on and tested for Java 21.

<!-- (Optional) Git: To use the features that involve Git, you must install Git and have it available in your system path so that VS Code can display it. On Macs, Git comes out of the box. On Linux, you can install Git with your distribution's package manager. On Windows, you can get Git from <https://git-scm.com>. -->

## Installing

The following instructions describe how to install the IMS Explorer for VS Code extension.

### 1. Install Visual Studio Code

IMS Explorer for VS Code requires **VS Code 1.102.3 or later**.
Download VS Code: [https://code.visualstudio.com/](https://code.visualstudio.com/)

> **Tip:** Microsoft’s _Visual Studio Code for Java Installer_ can automatically install VS Code and a Java SDK.

### 2. Install the IMS Explorer for VS Code Extension

There are several ways to download and install IBM IMS Explorer for VS Code. You can install it directly from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=IBM.ims-explorer-for-vscode) website or within the VS Code editor. Alternatively, you can download a ZIP of the extension from the [IBM Mainframe downloads](https://ibm.github.io/mainframe-downloads/downloads.html) with provided code signing signature files that you can use to verify the integrity of the downloaded files.

#### Installing IBM IMS Explorer for VS Code from the VS Code marketplace

1. Open **Visual Studio Code**.
2. Go to the **Extensions** panel. You can do this by clicking **View** > **Extensions**.
3. Search for **IMS Explorer for VS Code**.
4. Select the page that features the [IBM IMS Explorer for VS Code](https://marketplace.visualstudio.com/items?itemName=IBM.ims-explorer-for-vscode) and click **Install**.

#### Installing IBM IMS Explorer for VS Code from a VSIX file

You can also download the IBM IMS Explorer for VS Code extension from the [IBM Mainframe downloads](https://ibm.github.io/mainframe-downloads/downloads.html) website. Here, you can download the extension file directly. Use the following steps in VS Code to install the VSIX file manually.

1. Unzip the downloaded zip file.
2. Open the README.txt file in a text editor and follow the steps described there to verify the individual files with the provided code signing signatures.
3. To install the `ims-explorer-for-vscode-<version>.vsix` file in VS Code, click the **Extensions** icon in VS Code's activity bar to open the Extensions view.
4. Click the ... icon in the Extensions view's upper-right corner to reveal a drop-down menu of more actions.
5. In the drop-down menu that appears, click **Install from VSIX**.
6. Use the file picker that pops up to navigate to and select the VSIX file you downloaded, and then click **Install**.
7. The extension should be installed from the VSIX file.

## Extension settings

Configurations can be made in VS Code Extension settings in order to specify the following:

- Specific Java installations used for IMS connections
- JVM arguments for the IMS Connection
- Additional JAR files for IMS connections
- Logging level for IMS Explorer logs

## Configuring Java

The IMS Explorer for VS Code extension utilizes VS Code user settings to configure Java. These settings allow you to select the specific installation of Java to pick, in case you have several installations. Certain settings, such as how much memory you want the IMS Explorer for VS Code extension language servers to use, must be set at the JVM level.

### Selecting the Java installation to use

IMS Explorer for VS Code extension scans the following locations, in the order specified, for the first Java installation that is at least Version 21 and 64-Bit to be used. If the target Java fails to meet requirements, the remaining target locations will be scanned:

1. The `ims.explorer.connection.property.javaHome` VS Code user setting.
2. The `java.jdt.ls.java.home` VS Code user setting.
3. The `JAVA_HOME` environment variable.
4. The PATH defined for the environment in which IMS Explorer for VS Code runs (i.e. your default Windows or macOS path)
5. A typical platform-specific location. For example, on MacOS it will execute the `/usr/libexec/java_home -V` and on Windows the `where java.exe` commands to locate a valid Java installation.

Note that the methods at the end of the list require a significant amount of time as they are executing programs on your system. To improve startup times you should consider user settings as they provide the best startup performance.

If Java cannot be located check the VS Code Output view's IMS Explorer for VS Code tab for any error and try to fix the problem by either setting the `JAVA_HOME` environment variable or create an entry in your VS Code user settings.

To define a user setting use the Preferences > Settings menu and either locate the setting in the graphical editor under IMS Explorer for VS Code or edit the setting json file directly by adding an entry as follows using an absolute path name to the Java installation directory.

On Mac:

```json
"ims.explorer.connection.property.javaHome": "/Library/Java/JavaVirtualMachines/jdk21/Contents/Home"
```

On Windows:

```json
"ims.explorer.connection.property.javaHome": "C:\\Program Files\\Java\\jdk21"
```

### Configuring JVM arguments

JVM arguments are used for configuring connections to IMS. Use the following VS Code Setting example to configure JVM arguments such as memory heap allocation for IMS connections.

```json
"ims.explorer.connection.property.jvmArgs": "-Xms2g -Xmx4g -Denv=prod -Djavax.net.debug=ssl,handshake,trustmanager"
```

### Configuring additional JARs

Use the following VS Code Setting to specify additional JAR files required for IMS connections, such as a customized UDB driver or other dependencies. Separate multiple JAR paths with a semicolon (`;`). Do not use quotation marks around the paths.

```json
"ims.explorer.connection.property.additionalJars": "/Users/username/Downloads/udb-15.1.31.jar;/Users/username/Downloads/typeconvertars.jar"
```

## Configuring Zowe team configuration and IMS projects

IMS connection profiles are stored in your Zowe team configuration (`zowe.config.json`). IMS projects are stored in the open VS Code workspace folder, or in `~/ims-explorer/` when no folder is open. You can import projects from other locations in place, so you can keep project files in source control wherever they are.

### Configuring IMS project storage

IMS Explorer for VS Code uses the active VS Code workspace folder when one is open. When no workspace is open (**File** > **New Window**), it stores files in `~/ims-explorer/`, a regular folder in your home directory that is easy to find, back up, and put under Git. Projects created by earlier versions in `~/.vscode/ims-workspace/` stay visible, and IMS Explorer for VS Code offers to copy them to `~/ims-explorer/` once. The originals are never deleted. If a folder with the same name already exists there, the copy gets a `-1` suffix. You can also import existing projects from anywhere on disk in place into the IMS Projects view.

### Connection profiles in the Zowe team configuration

IMS Explorer for VS Code shares `zowe.config.json` with Zowe CLI and Zowe Explorer. The following profile types are supported:

| Profile type | Purpose                                                         |
| ------------ | --------------------------------------------------------------- |
| `ims-base`   | Shared settings and credentials that other IMS profiles inherit |
| `ims-db`     | An IMS database connection                                      |
| `ims-om`     | An IMS command connection                                       |
| `ims-tm`     | An IMS transaction connection                                   |

The extension provides IntelliSense for these profile types when you edit `zowe.config.json`. Credentials are stored in the Zowe secure vault (your operating system keychain) and are never written to the configuration file.

> **Upgrading from an earlier version?** Connections that were saved in `ims.connections.json` are copied to `zowe.config.json` automatically the first time the extension starts, and saved credentials are moved to the Zowe secure vault. The original file is not modified or deleted, and it is no longer used.

#### Global and project configuration

Profiles can be defined in the global configuration file in the Zowe home directory (`~/.zowe/zowe.config.json`), in a project configuration file in the open workspace folder, or in both. Each location can also have a user file, `zowe.config.user.json`, for settings that should not be committed. Profiles from all existing files are shown together in the IMS Connections view. When the same profile name is defined in more than one file, the more specific file takes precedence, in this order: project user, project, global user, global.

To choose the location, click **+** in the IMS Connections view, select **Create a New Team Configuration File** or **Edit Team Configuration File**, and then select **Global** or **Project**. The **Project** option is available only when a workspace folder is open in VS Code.

#### Create an `ims-base` profile

Define the properties that several connections have in common, such as `host`, `port`, `imsId`, `imsPlexName`, and the SSL settings, once in an `ims-base` profile. A property that is set on a connection takes precedence over the same property inherited from a parent. An `ims-base` profile is a parent only and is not shown as a connection.

```json
{
  "$schema": "./zowe.schema.json",
  "profiles": {
    "lpar1": {
      "type": "ims-base",
      "properties": {
        "host": "ims.example.com",
        "port": 8888,
        "imsId": "IMS1",
        "imsPlexName": "PLEX1"
      },
      "secure": ["user", "password"]
    }
  }
}
```

#### Use nested profiles

A profile that is defined inside the `profiles` block of another profile is a nested profile and inherits the properties of its parent. Nested profiles are identified by a dotted name. In the following example, the connections are named `lpar1.db`, `lpar1.om` and `lpar1.tm`.

```json
{
  "profiles": {
    "lpar1": {
      "type": "ims-base",
      "properties": {
        "host": "ims.example.com",
        "port": 8888,
        "imsId": "IMS1",
        "imsPlexName": "PLEX1"
      },
      "secure": ["user", "password"],
      "profiles": {
        "db": {
          "type": "ims-db",
          "properties": {
            "metadataSource": "IMS Catalog",
            "databaseName": "DFSCP000"
          }
        },
        "om": {
          "type": "ims-om",
          "properties": {}
        },
        "tm": {
          "type": "ims-tm",
          "properties": {}
        }
      }
    }
  }
}
```

A profile name must start with a letter and can contain letters, numbers, dots, underscores, and hyphens. When you add a connection from the IMS Connections view, enter a dotted name such as `lpar1.db` to create it inside an existing base profile named `lpar1`. If a connection does not set `host` or `port`, the default Zowe `base` profile can supply them.

#### Credentials

Credentials are resolved in the following order: the connection itself, each parent profile from the closest to the furthest, the default Zowe `base` profile, and then environment variables.

- **Base profile:** Run **IMS Explorer: Set IMS Base Profile Credentials** from the Command Palette to store a user name and password once on an `ims-base` profile. Every connection nested under it uses them. If a connection has no credentials anywhere above it, the credentials that you enter when you connect are stored on the closest `ims-base` parent instead of on the connection.
- **Connection:** Right-click a connection and select **Manage Credentials** to add, edit, or delete credentials. Credentials that you add to a connection override the inherited ones. Editing or deleting inherited credentials asks for confirmation and changes the credentials of the profile that owns them. You can also right-click a connection to select **Set as Default** or **Hide Profile**.
- **Environment variables:** Set both `ZOWE_OPT_USER` and `ZOWE_OPT_PASSWORD` in the environment from which you start VS Code to supply credentials without storing them. They are used only when no stored credentials are found, and stored credentials always take precedence.
- **Secure properties and environment variables:** Only credentials (`user` and `password`) can be specified in the `secure` array or supplied through environment variables. For secure SSL connections, SSL passwords (`sslTrustStorePassword` and `sslKeyStorePassword`) can also be added to the `secure` array or supplied through environment variables. All other connection properties (such as `host`, `port`, `databaseName`, and certificate paths) must be defined in the `properties` section.

### Connection configuration options

The `zowe.config.json` file supports additional configuration parameters for each IMS connection:

#### Show IMS Catalog metadata

You can control the visibility of system-level IMS catalog DBDs and PSBs (those starting with the `DFSC` prefix) by setting the `showIMSCatalogs` parameter in your connection configuration in the `zowe.config.json` file.

#### Auto-commit behavior

SQL queries executed through IMS Explorer for VS Code use auto-commit mode by default. This means that each SQL statement is automatically committed immediately after execution.

> **Note**: Auto-commit is always enabled and cannot be disabled. All SQL operations are committed automatically.

## Capabilities

The following sections offer a preview of the features available with the IMS Explorer for VS Code.

<!-- For a complete view of all available features and how to use them, see the online documentation. -->

### Welcome page

A Welcome page is displayed when IMS Explorer for VS Code is first opened, helping users get started quickly with guided steps and links to key features.

### IMS connection profiles

Create connections to IMS using the IMS Connections view. Connections are stored as profiles in your Zowe team configuration, either in the global file or in a project file that you can commit to Git. Three connection profile types are supported:

- **IMS Database** (`ims-db`) — connects to an IMS database via the IMS Catalog or a local IMS project as the metadata source.
- **IMS Command** (`ims-om`) — connects to IMS to execute Type 1 and Type 2 commands.
- **IMS Transaction** (`ims-tm`) — connects to IMS to execute and test IMS transactions.

To avoid repeating the same settings, define the host, port, IMS ID, IMSplex name, SSL settings, and credentials once in an `ims-base` profile. Connections that are nested under it, such as `lpar1.db`, `lpar1.om` and `lpar1.tm`, inherit those settings.

<!--![ ](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/connections_1_3.gif)-->

Create IMS database connection

<!-- ![Create IMS database connection](add-connection-ims-db_1_3.gif) -->

![Create IMS database connection](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/add-connection-ims-db_1_3.gif)

Create IMS command connection

<!-- ![Create IMS command connection](add-connection-ims-command_1_3.gif) -->

![Create IMS command connection](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/add-connection-ims-command_1_3.gif)

Create IMS transaction connection

![Create IMS transaction connection](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/add-connection-ims-transaction_1_3.gif)

### IMS connections tree and table views

You can add and manage multiple IMS database, IMS command, and IMS transaction connections in the IMS Connections tree view. Browse DBDs, PSBs, and PCBs for IMS databases using the IMS Connections tree view. You can use this view to:

- Add IMS database, IMS command, and IMS transaction connections
- Expand and collapse database connection contents to view DBDs, PSBs, and PCBs
- Select an individual DBD, PSB, or PCB and right-click to view segments and source code

In addition to segments and fields, IMS database DBDs, PSBs, and PCBs can also be viewed in a table with extended columns for DBDs, PSBs, Segments, and Fields. This allows simple click navigation between related PSBs and PCBs to find associated segments and fields. Breadcrumbs in the catalog and project table views show your current location. DDL and source code files that you open from the IMS Connections view are displayed with syntax highlighting.

[ ](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/databaseview_1_3.gif)

### IMS Projects

Create IMS projects to organize and execute SQL queries, IMS commands, and IMS transaction tests.

Select **+ New Project** in the IMS Projects view (or run **IMS Explorer: New Project** from the Command Palette), enter a name, and choose where to create the project:

- **Current Workspace** is shown when a folder is open in VS Code, and creates the project in that folder.
- **Default Location** is shown when no folder is open, and creates the project in `~/ims-explorer/`.
- **Browse Folder...** creates the project in any folder you pick. The project is listed in the IMS Projects view.

Choose which folders to include. All are selected by default, and at least one is required:

- **SQL** for SQL files.
- **DBD + PSB** for DBD and PSB sources.
- **COMMAND** for IMS command files.
- **TEST** for IMS Transaction Test Case (`.ttc`) and Test Suite (`.tts`) files.

Each project contains a `.imsexplorer` file that records the project name, its folders, and optional default connections. The file contains no credentials and is safe to commit to Git. It is not shown in the IMS Projects view.

In the IMS Projects view, each folder shows the number of files it contains, and SQL, command, and transaction test files show their associated connections.

Right-click a project and select **Add Folder to Project** to create a folder type that the project does not have yet. Select **Reveal in Finder / File Explorer** or **Open in Integrated Terminal** to work with the project's folder. Use the inline **Import from Catalog** action to import DBDs and PSBs into the project.

<!-- ![ ](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/sqlproject_1_3.gif) -->

Create IMS project for PSB and DBD

<!-- ![Create IMS database project](create-ims-database-project_1_3.gif) -->

![Create IMS database project](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/create-ims-database-project_1_3.gif)

Create IMS project for SQL

![Create IMS SQL project](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/create-ims-sql-project_1_3.gif)

Create IMS project for IMS commands

<!-- ![Create IMS command project](create-ims-command-project_1_3.gif) -->

![Create IMS command project](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/create-ims-command-project_1_3.gif)

Create IMS project for IMS transaction

![Create IMS transaction project](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/create-ims-transaction-project_1_3.gif)

#### Import existing projects

Select **Import Project...** in the IMS Projects view to add one or more existing project folders from any location. Projects are used in place, and files are not copied or moved. A folder is recognized as a project when it has a `.imsexplorer` file or at least one of the `SQL`, `DBD`, `PSB`, `COMMAND` or `TEST` folders. For any other folder, you are asked whether to initialize it. The missing IMS project folders are created, and existing files are left unchanged. Folders that are skipped, for example because they are already imported or overlap an imported project, are listed with the reason.

Imported projects show their folder location in the view.

#### Remove or delete a project

- **Remove from IMS Projects** takes a project out of the view. Files are never deleted. A removed project that is in the workspace or default location can be brought back with **Restore Hidden Projects** in the IMS Projects view title bar or Command Palette.
- **Delete Project** asks for confirmation and moves the project folder to the Trash (Recycle Bin on Windows).

![Remove or delete IMS project](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/remove-or-delete-ims-project_1_3.gif)

### Edit and execute SQL

Edit and execute SQL from an IMS project file against an IMS database using a specified database connection. DDL statements can also be run directly in the SQL editor. A results window is provided with a table containing the resulting query information. You can sort and filter results within the table.

Each result set from SQL queries are stored in a query history view. You can download SQL result sets as a CSV file.

<!--![Execute SQL](sqlresulthistory_1_3.gif) -->

![Execute SQL](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/run-sql-query_1_3.gif)

The **Sample SQL Queries** view provides ready-to-use DDL, DML, and `SELECT` templates. Open a template, or drag it directly into the SQL editor.

![Execute sample SQL Queries](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/run-sample-sql-query_1_3.gif)

### Execute IMS commands

Execute IMS Type 1 and Type 2 commands from a Command folder within an IMS project. Command results are displayed in a JSON Output view and a Command Output view, with execution status shown inline. Previously executed commands are available in the Command History.

A single command file can contain multiple IMS commands. Separate commands with new lines, and use the plus sign (`+`) at the end of a line to continue a command on the next line. To run only part of a file, select the lines and run **Run Selected IMS Command**. The Command History shows an execution summary with completion counts and elapsed time.

<!-- ![Execute IMS command](run-ims-command_1_3.gif) -->

![Execute IMS command](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/run-ims-command_1_3.gif)

### Import DBDs and PSBs from the IMS catalog

Select an IMS database connection from the IMS Connections View to import DBDs and PSBs from. Use advanced search to filter by name and choose to import referenced DBDs, referencing PSBs, or all instances directly into a project.

Import from catalog

<!-- ![Import from catalog](import-from-catalog_1_3.gif) -->

![Import from catalog](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/import-from-catalog_1_3.gif)

Advanced search and import of referenced DBDs and PSBs

<!--![Import from catalog](advance-search_1_3.gif)-->

![Advanced Search and references import](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/advance-search_1_3.gif)

### Edit DBD segment fields

Add, edit, move, and delete segment fields within DBDs in an IMS project. Changes are reflected in the source code and DDL views within the project.

Add fields

<!-- ![Add Fields](add-fields_1_3.gif) -->

![Add Fields](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/add-fields_1_3.gif)

Edit and delete fields

<!-- ![Edit and Delete Fields](edit-and-delete-fields_1_3.gif) -->

![Edit and Delete Fields](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/edit-and-delete-fields_1_3.gif)

### Compare and generate DDL

After editing a DBD in an IMS project, right-click the DBD in the IMS Projects view and select **Compare and Generate DDL** to apply your changes to the IMS catalog:

1. Select an IMS database connection. If it is not active, select **Connect Now**.
2. The extension compares the project DBD (target) with the active DBD in the IMS catalog (baseline).
3. Enter a name for the SQL file. If the name already exists, choose to overwrite the file or enter a new name.

The generated `ALTER` DDL covers DBD fields differences and ends with `COMMIT DDL;`. It is saved to the `SQL` folder of the project and opened in the editor. Review it, then run it with **Run SQL**. The DDL is never run automatically. If there are no differences, no file is created.

Adding or removing whole segments and comparing PSBs are not supported.

![Compare and generate DDL](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/compare-and-generate-ddl_1_3.gif)

### Visualize DBDs and PSBs

View DBDs and PSBs in an interactive hierarchical visualization, allowing visual navigation of segments and view of segment fields by expanding their contents. Swap between source, DDL, tables, or visualization as needed using tabs or context menus.

<!-- ![Visualize DBD and PSB](visualization_1_3.gif)> -->

![Visualize DBD and PSB](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/visualization_1_3.gif)

## Testing IMS transactions

IMS Explorer for VS Code includes a custom test runner that integrates with VS Code's Testing API. The test runner supports two types of test files:

- **`*.ttc` files**: Test case files
- **`*.tts` files**: Test suite files

### Quick start

1. In the IMS Projects view, right-click a project's **TEST** folder and select **Add Transaction Test File**. Select **Test Case file (.ttc)** and enter a name.
2. Follow the numbered steps in the generated file. Click **Select connection profile…** to choose an IMS Transaction connection, and then check whether your profile requires a separate transaction code.
3. Use **Import fields…** to load a COBOL message structure, or **Add field** to define fields manually. Set input field values to the data you want to send, and define the output fields to match the reply layout.
4. Optionally add assertions to check reply values. Expected values go in assertions, not in the output field definitions.
5. Save the file, and then run it from any of the following locations. The test sends your input to the selected IMS system.
   - Editor context menu: **Run Test At Cursor** or **Run Tests In Current File**.
   - Testing view: **Run Test** play button.
   - IMS Projects view, **TEST** folder: play button, or **Run Test Case…** from the context menu. You are asked which tests to run, and your choice is remembered for each file.
   - IMS Test Designer toolbar: **Run All**, **Run**, or **Run (n)**.

The generated file deliberately leaves the connection profile, default transaction code, and segment fields empty. Fill them in before you run the test. The file-level `transaction` is the default for every test. A test-level `transaction`, or the first input segment's fields when the profile's `inputMessageDataSegmentsIncludeLlzzAndTrancode` is `true`, overrides it. Commented YAML examples show how to define input fields, output fields, assertions, and optional per-test overrides. To use an example, remove its `# ` comment markers and keep the remaining indentation.

To group existing test case files, create a **Test Suite file (.tts)** and reference each test case by its top-level `name`.

### Features

- **Automatic discovery**: Tests are discovered automatically when files are created or modified
- **Hierarchical organization**: Tests are organized by file, suite, and individual test
- **Run**: Support for running tests
- **Test Explorer integration**: Full integration with VS Code's Test Explorer

![Execute IMS transaction](https://github.com/IBM/ims-explorer-about/raw/HEAD/readme/run-ims-transaction_1_3.gif)

## Support

To report issues or submit feedback about this extension, you can contact support or open an [issue in our GitHub repository](https://github.com/IBM/ims-explorer-about/issues). GitHub issues may also be used to submit requests for future enhancements.
