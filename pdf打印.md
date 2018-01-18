```
private void Printpdf(string filePath, string printerName, string pageSize)
        {
            doc = new PdfDocument();
            dialogPrint = new PrintDialog();
            doc.LoadFromFile(filePath);

            dialogPrint.AllowPrintToFile = false;
            dialogPrint.AllowSomePages = true;
            dialogPrint.PrinterSettings.MinimumPage = 1;
            dialogPrint.PrinterSettings.MaximumPage = doc.Pages.Count;
            dialogPrint.PrinterSettings.FromPage = 1;
            dialogPrint.PrinterSettings.ToPage = doc.Pages.Count;
            dialogPrint.PrinterSettings.PrinterName = printerName;

            //设置打印的起始页码
            doc.PrintFromPage = dialogPrint.PrinterSettings.FromPage;

            //设置打印的终止页码
            doc.PrintToPage = dialogPrint.PrinterSettings.ToPage;


            doc.PageSettings.Size = pageSize.ToUpper().Equals("A5") ? PdfPageSize.A5 : PdfPageSize.A4;
            //选择打印机
            doc.PrinterName = dialogPrint.PrinterSettings.PrinterName;


            PrintDocument printDoc = doc.PrintDocument;
            dialogPrint.Document = printDoc;

            PaperSize p = null;
            foreach (PaperSize ps in printDoc.PrinterSettings.PaperSizes)
            {
                if (ps.PaperName.Equals(pageSize.ToUpper()))
                {
                    p = ps;
                    break;
                }
            }

            printDoc.PrintController = new StandardPrintController();
            if (p != null)
            {
                printDoc.DefaultPageSettings.PaperSize = p;
            }
            printDoc.Print();

        }
```