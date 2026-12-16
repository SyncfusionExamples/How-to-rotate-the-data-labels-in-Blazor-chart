# How to rotate data labels in Syncfusion Blazor Chart

## Overview

This sample demonstrates how to rotate data labels in a Syncfusion [Blazor Charts](https://www.syncfusion.com/blazor-components/blazor-charts) column chart. The implementation binds a collection of weather report data to a column series and displays data labels directly within each column using the built-in chart data label feature.

It provides the support to rotate data label. Data label can be rotated by setting the  [EnableRotation](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartDataLabel.html#Syncfusion_Blazor_Charts_ChartDataLabel_EnableRotation) property to **true** and by setting the angle(in degrees) to the [Angle](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartDataLabel.html#Syncfusion_Blazor_Charts_ChartDataLabel_Angle) property of [ChartDataLabel](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartDataLabel.html#Syncfusion_Blazor_Charts_ChartDataLabel__ctor).

## Features

- **Rotated data labels** - Demonstrates how to rotate chart data labels to improve readability and presentation.
- **Custom label orientation** - Allows data labels to be displayed at different angles based on visualization requirements.
- **Enhanced label visibility** - Reduces label overlap when displaying large datasets or densely populated data points.
- **Improved Chart readability** - Makes axis and data labels easier to interpret in scenarios with limited display space.
- **Flexible data label configuration** - Supports customizing data label appearance, alignment, and rotation settings.
- **Space optimization** - Maximizes the usage of chart area by efficiently positioning labels without obscuring data.
- **Interactive data presentation** - Combines rotated labels with chart features such as tooltips, legends, and data markers.
- **Customizable visualization experience** - Enables developers to tailor label orientation to specific reporting and dashboard needs.
- **Syncfusion chart integration** - Showcases data label customization capabilities available in the Syncfusion Blazor Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`DataLabelRotation.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `DataLabelRotation.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

```cshtml 

@using Syncfusion.Blazor.Charts

<SfChart>

    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category" /> 

    <ChartSeriesCollection>
        <ChartSeries DataSource="@WeatherReports" XName="X" YName="Y" Type="ChartSeriesType.Column">
            <ChartMarker>               
                <ChartDataLabel Visible="true" EnableRotation="true" Position="Syncfusion.Blazor.Charts.LabelPosition.Middle" Angle="45">
                    <ChartDataLabelFont Size="20" ></ChartDataLabelFont>                    
                </ChartDataLabel>                
            </ChartMarker>
        </ChartSeries>
    </ChartSeriesCollection>

</SfChart>

@code {

    public class Data
    {
        public string X { get; set; }
        public double Y { get; set; }
    }

    public List<Data> WeatherReports = new List<Data>
    {
        new Data{ X= "Jan", Y= 3 },
        new Data{ X= "Feb", Y= 3.5 },
        new Data{ X= "Mar", Y= 7 },
        new Data{ X= "Apr", Y= 13.5 }
    };     
}

```

The following screenshot illustrates the output of the above code snippet.

**Output:**

![Roatated datalabel](/datalabel-rotation.png)

## References

* **Documentation**: https://help.syncfusion.com/chart-sdk/blazor/charts/data-labels