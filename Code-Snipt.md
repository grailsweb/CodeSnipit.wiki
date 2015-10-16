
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

```python
s1 = AdminConfig.getid('/Cell:centos7Cell01/Node:centos7Node01/Server:clserver01/')
print s1
pdefs = AdminConfig.showAttribute(s1, 'processDefinitions')[1:-1].split(' ')
for p in pdefs:
     print p
     if -1 != p.find("JavaProcessDef"):
           pdef = p
           break


pdef='(cells/centos7Cell01/nodes/centos7Node01/servers/clserver01|server.xml#JavaProcessDef_1420158801798)'				 
jvm=AdminConfig.showAttribute(pdef, 'ioRedirect')[1:-1].split(' ')[0]	
print jvm
print AdminConfig.showAttribute('('+jvm+')','stdoutFilename')

AdminConfig.modify('('+jvm+')', [['stdoutFilename', '/tmp/test.out']])
AdminConfig.save()

```


***


```ruby  
require 'redcarpet'  
markdown = Redcarpet.new("Hello World!")  
puts markdown.to_html  
```