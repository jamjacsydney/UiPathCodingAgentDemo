# UiPathCodingAgentDemo
UiPath Coding Agent Demo during the UiPath Sydney Meetup December 2026

## Reference Documentation
#### https://docs.uipath.com/coding-agents/standalone/latest/user-guide/overview
#### https://github.com/uipath/skills

## Three components work together to make this possible.
#### 1. Coding agent
#### 2. uip CLI (Command Line Interface)
#### 3. UiPath skills

## Install and set up using Power Shell
### Install Claude Code
irm https://claude.ai/install.ps1 | iex

### Install the uip CLI and UiPath skills for your coding agent, then authenticate to your UiPath organization.

### Prerequisites​
#### 1. A UiPath account with access to an organization and tenant.
#### 2. A supported coding agent installed.
#### 3. Administrator rights on your machine, so the installer can add runtimes.

irm https://download.uipath.com/uipath-cli/install.ps1 | iex

### This step will do the following
#### 1. Ensures Node.js 20 or later is installed.
#### 2. Installs the UiPath CLI from npm with npm install -g @uipath/cli.
#### 3. Runs uip skills install, which adds UiPath skills for the coding agents it detects on your machine.
#### 4. Installs the .NET SDK 8.0.
#### 5. Installs the .NET 10 runtime (the .NET Desktop Runtime 10 on Windows), used by uip rpa pack and uip codedapp convert.
#### 6. Installs Python 3.11 through 3.15.

## Some usefule uip commands

#### 1. uip --help
#### 2. uip login
#### 3. uip skills install
#### 4. uip rpa run --file-path "Main.xaml" --project-dir "C:/Projects/GCP/RPA/Demo" --skip-build --output json

## 34 UiPath Skills available as of now

### https://github.com/uipath/skills

#### uipath-a2a-agents	  -  In-development
#### uipath-activity-migrator	  -  In-development
#### uipath-admin	  -  Stable
#### uipath-agents	  -  Stable
#### uipath-aops	  -  Preview
#### uipath-api-workflow	  -  Stable
#### uipath-automationhub	  -  Stable
#### uipath-bundles	  -  Preview
#### uipath-coded-apps	  -  Stable
#### uipath-connector-builder	  -  In-development
#### uipath-documents	  -  Preview
#### uipath-extension	  -  Preview
#### uipath-feedback	  -  Stable
#### uipath-functions	  -  Preview
#### uipath-genome	  -  Preview
#### uipath-governance	  -  Preview
#### uipath-human-in-the-loop	  -  Stable
#### uipath-insights	  -  Preview
#### uipath-ixp	  -  Stable
#### uipath-maestro-bpmn	  -  Stable
#### uipath-maestro-case	  -  Stable
#### uipath-maestro-flow	  -  Stable
#### uipath-mcp-servers	  -  Preview
#### uipath-ontology	  -  Preview
#### uipath-planner	  -  Stable
#### uipath-platform	  -  Stable
#### uipath-process-mining	  -  Preview
#### uipath-review	  -  Preview
#### uipath-rpa	  -  Stable
#### uipath-rules	  -  In-development
#### uipath-solution	  -  Stable
#### uipath-tasks	  -  Stable
#### uipath-test	  -  Preview
#### uipath-troubleshoot	  -  Stable
#### uipath-vertical-solutions	  -  Preview

## Sample Prompt
I have provoded 2 files for your reference. @\Data\Input\Sample.xlsx & @\Data\Input\Sample.xml. 
Your task is to read the @\Data\Input\Sample.xlsx file and convert it to an xml file. 
Use the @\Data\Input\Sample.xml file as the reference for the structure of the xml file. 
Keep the structure as it is, when you create the output file.
Do not look for any previous skills but do entirely from scratch.
Develop using uipath development best practises.
You can use coded workflow for the data processing and file creation whereever possible.
