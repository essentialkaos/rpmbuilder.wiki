If you have a big bunch of default options, you can define them all in the preferences file. Create a new file in your home directory and name it `.rpmbuilder`.

Add options supported by `rpmbuilder` to this file. Use a colon (`:`) as a separator for option name and value. 

Example:

```yaml
# File with build nodes
remote: ~/builders.list

# Path to private key
key: ~/.ssh/terra-farm

# We'd like to use only perfect spec files
perfect: true

# Run build in parallel
parallel: true
```