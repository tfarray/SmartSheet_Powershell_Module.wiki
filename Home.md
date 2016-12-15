# Welcome to the SmartSheet_Powershell_Module wiki!
## Installation of the module
* Copy the directory Smartsheet to C:\Program Files\WindowsPowerShell\Modules\
** Run powershell 
    Set-ExecutionPolicy bypass
    Set-SmartSheetAPIToken [Your Token]
    import-module smartsheet
## Get a smartsheet
    $ss = get-smartsheet MySmartSheet
    $ss.table | ft -autosize

