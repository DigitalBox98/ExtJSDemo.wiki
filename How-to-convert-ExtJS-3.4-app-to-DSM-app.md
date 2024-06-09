
# Workflow overview

- Create your ExtJS 3.4 based on ExtJSDemo
- Test it locally in browser until OK
- Convert it to DSM by introducing SYNO.SDS.AppInstance and SYNO.SDS.AppWindow (check ExtJSDemo for DSM as a reference)
- Convert classes from ExtJS to DSM in the .js file (see below table)
- Package the DSM app to spk (you can use spksrc)
- Deploy and test it on your NAS 


# From ExtJS 3.4 to DSM 

| ExtJS | DSM | Comments |
|----------|-------------|-------------|
| Ext.grid.GridPanel | SYNO.ux.GridPanel | ||
| Ext.form.FormPanel | SYNO.ux.FormPanel | ||
| Ext.Window | SYNO.SDS.ModalWindow | ||
| Ext.Msg.alert('Title', 'Message') | this.getMsgBox().alert('Title', 'Message'); | this = SYNO.SDS.BaseWindow |
