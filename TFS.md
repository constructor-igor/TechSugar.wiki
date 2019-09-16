
how to mark a changes set as merged
```cmd
set SystemExeFile="C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\tf.exe"

set Chengeset="<change set number>"
set StartChengeset=%Chengeset%
set EndChengeset=%Chengeset%

set ServerSource="$/<TFS Server path>"
set LocalTarget=<name of the folder of the mapped branch>

%SystemExeFile% merge /discard /version:%StartChengeset%~%EndChengeset% %ServerSource% %LocalTarget% /recursive

pause
```