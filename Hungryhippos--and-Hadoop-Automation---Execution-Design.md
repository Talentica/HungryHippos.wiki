# Execution Design


1. vagrant_init_caller.sh  calls to multiple funtions defined in vagrant_init_functions.sh

2. vagrant_init_caller.sh calls Vagrantfile

3. Vagrantfile calls vagrant_functions.rb which creates multiple nodes and install chef cookbooks ( located at chef/src/cookbooks ) on each node.


### Hungryhippos Automation: 

1. hungryhippos_operations.sh calls to multiple funtions defined in vagrant_init_functions.sh

### Hadoop Automation

1. hadoop_op.sh calls to multiple funtions defined in vagrant_init_functions.sh