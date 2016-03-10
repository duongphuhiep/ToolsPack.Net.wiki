```Csharp
private void importBtn_Click(object sender, EventArgs e)
		{
			try
			{
				var busyForm = new BusyForm();

				busyForm.Shown += async (sd, args) =>
				{
					try
					{
						var importer = new ImporterMulti(
						GetNonEmptyValue(this.loginEdt),
						GetNonEmptyValue(this.passwordEdt),

						//Init GUI before launch
						string outputPath = "";
						this.outputEdt.Text = "";

						await Task.Run(() =>
						{
							importer.Run(out outputPath);
						});

						//Display result to GUI after launch
						this.outputEdt.Text = outputPath;
					}
					catch (Exception ex)
					{
						Log.Error(ex);
						errorReporter.Show(ex);
					}
					finally
					{
						busyForm.Close();
					}
				};

				busyForm.ShowDialog(this);
			}
			catch (Exception ex)
			{
				Log.Error(ex);
				errorReporter.Show(ex);
			}
		}
```