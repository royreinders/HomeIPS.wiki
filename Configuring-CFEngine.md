Install CF-Engine on both the server and the client(s). Using either to pre-compiled versions available on their site or using the newest version by cloning their Github repo and compiling it yourself. Make sure you install the community edition instead of the Enterprise edition.
On the server: bootstrap CF-Engine to itself using “sudo cf-agent –bootstrap <ip of the server>”. 
When bootstrapping to a machines own IP CFEngine will automatically set up that machine as the server. 
You can now bootstrap your clients to the server using the same command “sudo cf-agent –bootstrap <ip of the server>”.
Now create a policy… Below an example of a policy we use to transfer rules:
`body common control`
`{                       `
`bundlesequence  => { "copyrules" };`
`inputs => { "/var/cfengine/inputs/lib/3.7/stdlib.cf" };`
`}`

`bundle agent copyrules`
`{`
`files:`

     `"/etc/snort/rules/filename.rules" #Path of destination file`

      `comment => "Copy a file from the policy server to the agent",`
    `copy_from => secure_cp("<path to file on server>", "<server IP>"); # Copy remotely from path/filename and specified host`
`}`

You can check the newly made promise for (syntax) errors with the following command: “sudo cf-promises <policyname.cf>”. For more verbose debugging add the “-d” flag. If you don’t get any output your policy passed the check. Next you can test-run the policy against your system by issuing the following command: “sudo cf-agent -Kf /tmp/my-policy.cf”. If everything works like it should the file should now be created.
Now the policy works we can add it to the promises.cf file located in /var/cfengine/masterfiles/promices.cf. First place the newly made policy in the masterfiles folder (or in a sub directory withing the masterfiles folder) and add it to promises.cf as follows:
You need to add it to the bundlesequence list as well as the inputs list. 
 
Now that’s done you can do a final check on the promises.cf file to make sure you haven’t made any mistakes with the “cf-promises promises.cf” command.

The way this is all going to work:
CFEngine will copy everything that is in the masterfiles folder on the server to the /inputs folder on all the bootstrapped clients. Depending on what’s in the promises.cf file all agents will now execute the required promises. In our case that means that it’ll be copying some files.
This repeats itself every 5 minutes. So every 5 minutes all agents will get a copy of all policy files and instructions on what to do with them. 

ToDo: Set source folder outside of masterfiles folder and give add permissions to acces those remotely.
