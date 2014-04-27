Getting started with ActiveMQ is a relatively simple process:

1. Download latest version of `ActiveMQ` from the [website](http://activemq.apache.org/download.html). Be sure to download the correct archive since the content is different:
 1. For **UNIX** based systems the `.tar.gz' file (`apache-activemq-X.Y.Z-bin.tar.gz`)
 1. For **Windows** the `.zip` file (`apache-activemq-X.Y.Z-bin.zip`) 
1. Extract the archive to your harddrive.
 1. The location is from now referred as `ACTIVEMQ_HOME`.
1. Jump into the director `cd ACTIVEMQ_HOME` 
1. Start the application
 1. **UNIX**
  1. Direct: `./bin/activemq`
  1. Via the [http://wrapper.tanukisoftware.com/doc/english/launch.html](service wrapper) `./bin/[unixname]/activemq`
 1. **Windows**
  1. Direct `bin\activemq.bat`
  1. Via the [http://wrapper.tanukisoftware.com/doc/english/launch.html](service wrapper) `bin\[win32|win64]\activemq.bat`
1. Customize ActiveMQ by modifying ``ACTIVEMQ_HOME/conf/activemq.xml`
 1. Read the book voor these advanced topics.
