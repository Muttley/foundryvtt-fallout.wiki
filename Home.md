# Setting up Your Development Environment
The following software/versions are required for building and testing the system at the current time.

 - NodeJS v22.x

If you use the Visual Studio Code editor, a number of helpful extensions are recommended (but not required):

 - EditorConfig for VS Code
 - ESLint
 - i18n Ally
 - Prettier - Code formatter
 - Todo Tree

## Installation
### Check Out the Code
Check out the repository with either HTTPS or SSH:

#### HTTPS Checkout
```
git clone https://github.com/Muttley/foundryvtt-fallout.git
```

#### SSH Checkout
```
git clone git@github.com:Muttley/foundryvtt-fallout.git
```

### Build the System
Change directory into the newly checked out repository and run the following steps:

#### Install NodeJS Modules
```
npm install
```

#### Build the System
```
npm run build
```
You should see something like the following output:
```
❯ npm run build

> build:watch
> gulp

[13:59:17] Using gulpfile ~/projects/foundryvtt-fallout/gulpfile.mjs
[13:59:17] Starting 'default'...
[13:59:17] Starting 'compileSass'...
[13:59:17] Starting 'lintJavascript'...
[13:59:17] Starting 'compileJavascript'...
[13:59:17] Finished 'compileSass' after 382 ms
[13:59:17] Finished 'lintJavascript' after 537 ms
[13:59:17] Finished 'compileJavascript' after 673 ms
```

#### Link the System to Foundry
Change directory to the `systems` directory your Foundry VTT Data folder and create a symbolic link to the respitory `system` directory:

##### Linux or OS X
```
cd <foundry_data_folder>/systems
ln -s <repository_directory>/system fallout
```

##### Windows
```
cd %localappdata%\FoundryVTT\Data\systems
mklink /d fallout <reposity_directory>\system
```

### Run Foundry VTT
Once the above steps are completed you should be able to run Foundry VTT and create a new World for the fallout as you would for any other system.

## Development Workflow
Within the repository you can run the following to compile the system and then watch files for changes:
```
npm run build:watch
```
This will allow you to make changes to the code within the repository and then just use `F5` to refresh Foundry and pick up the changes for testing.

**NOTE:** Ensure the "Hot-Reload Package Files" FoundryVTT setting is enabled to ensure that changes you make to templates, css or i18n configurations are reflected immediately in FoundryVTT without having to reload.

# Coding Style
Please use the existing code as a guide, as well as conforming to [Editor Config](https://editorconfig.org) and [ESLint](https://eslint.org) settings included within the repository.

There are a few golden rules which should be adhered to:

 - All files should be in **UTF-8** format with LF end-of-lines
 - **Tabs** are used for indentation
 - Trailing whitespace should be trimmed before committing code

Other than that, use your best judgement and try to make your code as easy to read as possible, with sensible variable names, etc.

If you are a new developer, the [Code Complete](https://www.amazon.co.uk/Code-Complete-Practical-Handbook-Construction/dp/0735619670) book by Steve Mcconnell is an excellent starting place.

# Restrictions

The use of AI to generate code or assets for contribution are not permitted under any circumstances.