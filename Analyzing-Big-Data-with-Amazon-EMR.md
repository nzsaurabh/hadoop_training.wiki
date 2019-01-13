# Getting Started
* Create an Amazon EMR cluster using Quick Create options in the AWS Management Console.
* Submit a Hive script as a step to process data stored in Amazon Simple Storage Service (Amazon S3).
* Remeber that charges accrue for cluster instances at the per-second rate for Amazon EMR pricing and for the storage of query output files that you store in Amazon S3.

# The setup
* specify an Amazon S3 bucket and folder to store the output data from a Hive query.
* folder names can't end in numbers; can't have upper case letters.
* bucket names must be unique across all AWS accounts.
* create EC2 key pair, depending on your operating system.
