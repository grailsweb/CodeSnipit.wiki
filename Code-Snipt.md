
***
Welcome to the Grails Web 

Code to update IORedirect

```python
o=AdminConfig.getid('/Cell:centos7Cell01/Node:centos7Node01/Server:clserver01/JavaProcessDef:/OutputRedirect:/')
print AdminConfig.showAttribute(o,'stdoutFilename')
errFile = ['stderrFilename', '/tmp/navtive_stderr.log']
outFile = ['stdoutFilename','/tmp/native_stdout.log']
AdminConfig.modify(o, [errFile,outFile])
AdminConfig.save()
print AdminConfig.showAttribute(o,'stdoutFilename')
```

***


```ruby  
require 'redcarpet'  
markdown = Redcarpet.new("Hello World!")  
puts markdown.to_html  
```