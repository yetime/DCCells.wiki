Added additional c library file with helper functions, changed the xparser Makefile template, so it is included in each round of compilation...

Added liblgsl libraries to Makefile template for ODE integration

Bug: If no agents are present who read from a message board (cause they weren't generated at that point in time) some fuck-up happens to the lock and unlock of the messageboards...

Fix: xparser main.tmpl lines 398-406
```
/* For each message check if their exists agents that input/output the message */
<?foreach message?>FLAME_$name_message_board_write = 0;
FLAME_$name_message_board_read = 0;
/* Sending agents */
<?foreach sendingxagent?>if($name_$start_state_state->agents != NULL) FLAME_$message_name_message_board_write = 1;
<?end foreach?>
/* Reading agents */
 <?foreach readingxagent?>if($name_$start_state_state->agents != NULL) FLAME_$message_name_message_board_read = 1;
<?end foreach?>
```

Changed to:

```
<?foreach sendingxagent?> FLAME_$message_name_message_board_write = 1;
<?end foreach?> 
<?foreach readingxagent?> FLAME_$message_name_message_board_read = 1;
<?end foreach?>
```