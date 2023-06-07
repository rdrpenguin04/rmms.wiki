# CLAP
# VST
# LADSPA
# Native LMMS plugins
An interesting idea, but given LMMS' heavy dependence on Qt, I doubt its worth creating a plugin host for them.

# Native RMMS plugins 
Sounds very difficult to implement. Given that Rust doesn't have its own stable ABI yet, we have to use the C ABI when creating our own plugin descriptor. It doesn't sound too hard unless we factor GUI support too.