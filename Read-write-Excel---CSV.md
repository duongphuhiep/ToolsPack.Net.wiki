Useful code-snippets

## Read excel with [EPPlus]

```csharp
using (var excel = new ExcelPackage(new FileInfo(this.excelFilePath)))
{
	var activeSheet = excel.Workbook.Worksheets[1];
	var lastRow = activeSheet.Dimension.End.Row;
	for (int i = 1; i <= lastRow; i++)
	{
		var nullableDate = activeSheet.Cells[i, 2].GetValue<int?>();
		var date = SylkBaseDate.DateTime.AddDays(nullableDate.Value);

		Journal = activeSheet.Cells[i, 3].GetValue<string>();
		var debit = activeSheet.Cells[i, 7].GetValue<decimal?>();
	}
}
```

## Write excel with [EPPlus]

http://zeeshanumardotnet.blogspot.fr/2011/06/creating-reports-in-excel-2007-using.html
```csharp
using (var excel = new ExcelPackage(outputFile))
{
	var sheet = excel.Workbook.Worksheets.Add("Compta");

	//header
	sheet.Cells[1, 1].Value = "Source";
	sheet.Cells[1, 2].Value = "Date";
	sheet.Cells[1, 3].Value = "FactureId";
	..

	//header color
	var headerRange = sheet.Cells[1, 1, 1, 10];
	headerRange.Style.Fill.PatternType = ExcelFillStyle.Solid;
	headerRange.Style.Fill.BackgroundColor.SetColor(Color.Gray);
	headerRange.Style.Font.Bold = true;

	//write date
	var dateCell = sheet.Cells[row, 2];
	dateCell.Value = bo.Date;
	dateCell.Style.Numberformat.Format = "yyyy-mm-dd hh:MM"; //"[$-x-sysdate]dddd, mmmm dd, yyyy" or "m/d/yyyy"
	dateCell.Style.HorizontalAlignment = ExcelHorizontalAlignment.Left;

	var idCell = sheet.Cells[row, 3];
	idCell.Value = bo.Id;
	idCell.Style.HorizontalAlignment = ExcelHorizontalAlignment.Right;

	//set border
	sheet.Row(row).Style.Border.Top.Style = ExcelBorderStyle.Medium;
}
```

## Read CSV with [CsvHelper]
```csharp
using (var textReader = File.OpenText(feeFilePath))
{
	using (var csv = new CsvReader(textReader))
	{
		csv.Configuration.Delimiter = ";";
		csv.Configuration.TrimFields = true;
		int row = 1;
		while (csv.Read())
		{
			try
			{
				row++;
				var client = csv.GetField<string>(0);
				var fee = ParseDecimal(csv.GetField<string>(1));
				...
			}
			catch (Exception ex)
			{
				throw new InvalidDataException("Failed to read " + feeFilePath + " on row " + row, ex);
			}
		}
	}
}
```

[CsvHelper]: https://joshclose.github.io/CsvHelper/
[EPPlus]: http://epplus.codeplex.com/