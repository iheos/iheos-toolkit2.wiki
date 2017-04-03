Toolkit has it own Patient ID manager and it works as follow.
There is two different types of Patient ID in toolkit, the ones specific to the user that are stored in his browser's cookies and the environment related Patient IDs, stored in the External cache.

## External cache Patient IDs
As mentioned before, the patient IDs stored in the external cache depend on the environment. This means that each environment can have its own list of Patient IDs that will be stored at the following location:

     EC/environment/<env_name>/pids.txt

This file is built based on a merge between the file design that already existing in toolkit and the design of a csv file. 

Here is the exact pattern (note that the square brackets are required in the file):

    [pid,pid,pid,..., full name<linebreak> 
    pid,pid,...,full name<linebreak>
    pid,pid,pid,pid,...,full name]

As you can see above, a Patient can have several PIDs. The toolkit parser for this _favorite patient IDs_ configuration file is made so the number of different PIDs given before the _full name_ is not important. They will all be important no matter how many there are. So two lines of the same file can have a different number of PIDs. These EC configured PIDs can not be deleted from the toolkit's interface.

## User Patient IDs (in Cookies)
All the PIDs specifically created by the user are stored in this one's browser cookies. The formatting of the user's PIDs for Cookies is the same than the one used for the EC PIDs.
The only difference is in the actual management of PIDs since the user's PIDs can be deleted from the toolkit's interface by the user, when the EC configured PIDs can not.