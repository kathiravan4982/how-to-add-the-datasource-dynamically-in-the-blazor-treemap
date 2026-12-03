# Change the Data Source Dynamically in Blazor TreeMap

## Project Overview
This sample demonstrates how to change the data source dynamically in the Syncfusion [Blazor TreeMap](https://www.syncfusion.com/blazor-components/blazor-treemap) component. Two lists of countries are available, and two buttons let you switch between them. When the data source is updated, the TreeMap refreshes automatically.

## Features
- Uses the Syncfusion Blazor `SfTreeMap` component to display country values as a TreeMap.
- Defines two lists, `ListOne` and `ListTwo`, as `ObservableCollection<Country>` collections.
- Binds the selected list to the [DataSource](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.TreeMap.SfTreeMap-1.html#Syncfusion_Blazor_TreeMap_SfTreeMap_1_DataSource) property through the `Sublist` property.
- Maps the `Country.Value` property through `WeightValuePath` and the `Country.Name` property through `LabelPath` in `TreeMapLeafItemSettings`.
- Provides the **Show List 1** and **Show List 2** buttons to assign the corresponding list to `Sublist`.
- Refreshes the TreeMap automatically when the data source changes.

## Prerequisites
Ensure the following requirements are met before running this project:
- Visual Studio 2022 version 17.14 or later, or Visual Studio Code with the C# Dev Kit extension
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) or later

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/how-to-add-the-datasource-dynamically-in-the-blazor-treemap.git
```
### Run the Application
**Visual Studio 2022**

1. Open the cloned repository folder.
2. Open the solution file:

   `TreeMap.sln`

3. Restore the NuGet packages by rebuilding the solution.
4. Set the startup project to:

   `TreeMap`

5. Build the solution.
6. Run the application using `Ctrl+F5`.
7. Open the application URL displayed by Visual Studio after launch.
8. Click **Show List 1** and **Show List 2** and verify that the TreeMap data changes.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory:

```bash
cd how-to-add-the-datasource-dynamically-in-the-blazor-treemap
```

4. Restore the NuGet packages:

```bash
dotnet restore
```

5. Run the project:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.
7. Click **Show List 1** and **Show List 2** and verify that the TreeMap data changes.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor TreeMap data binding documentation](https://blazor.syncfusion.com/documentation/treemap/data-binding)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
