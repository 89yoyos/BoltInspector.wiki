# Get Bolt Inspector
Bolt Inspector is currently only available as Source Code. So, to get/use Bolt Inspector, you need to download this repository. This can be done by using this command:

`go get -u github.com/89yoyos/BoltInspector.git`

Alternatively, if you do not wish to clone the repo, you can [download it as a zip](https://github.com/89yoyos/BoltInspector/archive/master.zip) and unpack it to the desired location.

Once you have the files, you will need to build the application. This is done with this command:

`go install BoltInspector`

> Note: for this to work, the directory "BoltInspector" must be in your GOPATH.

> Additionally, if you need Bolt Inspector compiled in some specific, special way, you'll need to pass more arguments to the above command. But, if your use case is abnormal enough to require that, you probably already know what to do.

Once you've done this, you should end up with a "BoltInspector" executable you can run.

If something fails at this point, it's probably something wrong with your Go installation, your directory set up, or something like that, rather than a problem within Bolt Inspector. However, feel free to open an [issue thread](https://github.com/89yoyos/BoltInspector/issues) anyway; I'll assist if I can.