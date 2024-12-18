![Html2Pdf Logo](https://raw.githubusercontent.com/angelobelchior/Html2Pdf/refs/heads/main/src/icon.png)

[![.NET](https://github.com/angelobelchior/Html2Pdf/actions/workflows/dotnet.yml/badge.svg)](https://github.com/angelobelchior/Html2Pdf/actions/workflows/dotnet.yml)
[![NuGet version (Html2Pdf.Lib)](https://img.shields.io/nuget/v/Html2Pdf.Lib.svg?style=flat-square)](https://www.nuget.org/packages/Html2Pdf.Lib/)

# The best tool to convert HTML to PDF in .NET

Html2Pdf.Lib is an Open Source library with an [MIT license](https://en.wikipedia.org/wiki/MIT_License) that converts an HTML file into a PDF file.

This library was built using [wkhtmltopdf](https://wkhtmltopdf.org/), which is a command-line tool for converting HTML files to PDFs using the [QT Webkit](https://wiki.qt.io/Qt_WebKit) rendering engine.

No secret: The C# code simply calls the wkhtmltopdf executable and passes the necessary parameters. It's that simple: ```wkhtmltopdf -q --margin-bottom 10 --margin-left 10 --margin-right 10 --margin-top 10 -s A4```

There are many other parameters to configure the conversion, such as page size, margins, orientation, image quality, etc.

However, it is important to note that [wkhtmltopdf](https://github.com/wkhtmltopdf/wkhtmltopdf) was discontinued in 2020, with its [repository](https://github.com/wkhtmltopdf/wkhtmltopdf) archived in 2023 and no longer supported. But it is still a widely used tool that works very well.

[Go to Documentation](Documentation)
