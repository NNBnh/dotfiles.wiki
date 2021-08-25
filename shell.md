# ~~The job of the shell (WIP)~~
> Just use a proper programing language (e.g: [Ruby](https://www.ruby-lang.org)).

## General characteristics
|`#TODO` |Feature                                                                    |
|--------|---------------------------------------------------------------------------|
|Yes     |Platform-independent                                                       |
|GPL3    |License                                                                    |
|Yes     |Source code availability                                                   |
|Readline|User interface                                                             |
|Readline|Mouse support                                                              |
|Readline|Unicode support                                                            |
|No      |ISO 8601 support                                                           |
|*???*   |Console redirection                                                        |
|Yes     |[Stream redirection](https://en.wikipedia.org/wiki/Redirection_(computing))|
|Yes     |Configurability                                                            |
|Yes     |Startup/shutdown scripts                                                   |
|Yes     |Batch scripts                                                              |
|Readline|Logging                                                                    |
|Yes     |Available as statically linked, independent single file executable         |

## Interactive features
|`#TODO` |Feature                                                                                                                              |
|--------|-------------------------------------------------------------------------------------------------------------------------------------|
|Readline|                     [Command name completion](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Completions)               |
|Readline|                             [Path completion](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Completions)               |
|Readline|                 [Command argument completion](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Completions)               |
|Command |                         [Wildcard completion](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Completions)               |
|Readline|                             [Command history](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Command_history)           |
|*???*   |                   [Mandatory argument prompt](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Mandatory_argument_prompt) |
|Readline|                       [Automatic suggestions](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Automatic_suggestions)     |
|Command |                  [Colored directory listings](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Colored_directory_listings)|
|Readline|                           [Text highlighting](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Text_highlighting)         |
|Readline|                         [Syntax highlighting](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Syntax_highlighting)       |
|Readline|[Directory history, stack or similar features](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Directory_history)         |
|Readline|                   [Implicit directory change](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Implicit_directory_change) |
|Readline|                             [Auto correction](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Autocorrection)            |
|Readline|                      [Integrated environment](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Integrated_environment)    |
|Readline|                                    [Snippets](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Snippets)                  |
|Readline|                                [Value prompt](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Value_prompt)              |
|Readline|                         [Menu/options prompt](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Menu/options_selector)     |
|Command |                          [Progress indicator](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Progress_indicator)        |
|Readline|                      [Context sensitive help](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Context_sensitive_help)    |
|No      |                             [Command builder](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Command_builder)           |

## Programming features
|`#TODO`|Feature                                                                                                                           |
|-------|----------------------------------------------------------------------------------------------------------------------------------|
|Yes    |[Functions](https://en.wikipedia.org/wiki/Subroutine)                                                                             |
|Yes    |[Exception handling](https://en.wikipedia.org/wiki/Exception_handling)                                                            |
|Command|Search & replace on variable substitutions                                                                                        |
|Command|[Arithmetic](https://en.wikipedia.org/wiki/Arithmetic)                                                                            |
|No     |[Floating point](https://en.wikipedia.org/wiki/Floating_point)                                                                    |
|Command|Math function library                                                                                                             |
|No     |[Linear arrays](https://en.wikipedia.org/wiki/Array_data_type) or [lists](https://en.wikipedia.org/wiki/List_(abstract_data_type))|
|No     |[Associative arrays](https://en.wikipedia.org/wiki/Associative_array)                                                             |
|Command|[Lambda functions](https://en.wikipedia.org/wiki/Lambda_calculus)                                                                 |
|Yes    |[Eval function](https://en.wikipedia.org/wiki/Eval)                                                                               |
|Command|[Pseudorandom number generation](https://en.wikipedia.org/wiki/Pseudorandom_number_generator)                                     |
|*???*  |[Bytecode](https://en.wikipedia.org/wiki/Bytecode)                                                                                |

## String processing and filename matching
|`#TODO`|Feature                                                                                                                                       |
|-------|----------------------------------------------------------------------------------------------------------------------------------------------|
|Command|String processing                                                                                                                             |
|Command|[Alternation](https://en.wikipedia.org/wiki/Alternation_(string_expansion)) ([Brace expansion](https://en.wikipedia.org/wiki/Brace_expansion))|
|Command|Pattern matching ([regular expressions](https://en.wikipedia.org/wiki/Regular_expression) built-in)                                           |
|Command|Pattern matching (filename [globbing](https://en.wikipedia.org/wiki/Glob_(programming)))                                                      |
|Command|Globbing qualifiers (filename generation based on file attributes)                                                                            |
|Command|[Recursive globbing](https://en.wikipedia.org/wiki/Recursive_globbing) (generating files from any level of subdirectories)                    |

## Inter-process communication
|`#TODO` |Feature                                                                                                                                              |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
|Yes     |[Pipes](https://en.wikipedia.org/wiki/Pipeline_(software))                                                                                           |
|Yes     |[Command substitution](https://en.wikipedia.org/wiki/Command_substitution)                                                                           |
|Command |[Process substitution](https://en.wikipedia.org/wiki/Process_substitution)                                                                           |
|No      |Subshells                                                                                                                                            |
|No      |[TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)/[UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) connections as streams|
|No      |[Keystroke stacking](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Keystroke_stacking)                                                  |

## Security features
|`#TODO` |Feature                                                                                                                    |
|--------|---------------------------------------------------------------------------------------------------------------------------|
|Command |[Secure (password) prompt](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Secure_prompt)                       |
|*???*   |[Encrypted variables/parameters](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Encrypted_variables/parameters)|
|*???*   |File/directory passwords                                                                                                   |
|*???*   |[Execute permission](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Execute_permission)                        |
|*???*   |[Untrusted script blocking](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Untrusted_script_blocking)          |
|*???*   |[Restricted shell subset](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Restricted_shell_subset)              |
|*???*   |[Safe data subset](https://en.wikipedia.org/wiki/Comparison_of_command_shells#Safe_data_subset)                            |

---

# Operator
|Operator                  |`#TODO`   |
|--------------------------|----------|
|<kbd>␣</kbd>, <kbd>↹</kbd>|**Keep**  |
|`\`                       |**Keep**  |
|`"`                       |**Keep**  |
|`'`                       |**Remove**|

|Operator         |`#TODO`        |
|-----------------|---------------|
|`;`, <kbd>↵</kbd>|**Keep**       |
|`&`              |`back COMMANDS`|
|`&&`             |`; and`        |
|`\|\|`           |`; or`         |

|Operator   |`#TODO`           |
|-----------|------------------|
|`\|`       |**Keep**          |
|`<`        |`cat FILES \|`    |
|`<<`, `<<<`|`echo STRINGS \|` |
|`>`        |`\| pipe FILES`   |
|`>>`       |`\| pipe -a FILES`|

|Operator|`#TODO`                      |
|--------|-----------------------------|
|`$`     |**Keep**                     |
|`~`     |`$HOME`                      |
|`$()`   |`(COMMANDS)`                 |
|`${}`   |`(echo $VALUES \| STRINGCMD)`|
|`<()`   |`(COMMANDS \| psub)`         |

|Operator                 |`#TODO`      |
|-------------------------|-------------|
|`?`, `*`, `**`, `[]` `{}`|`(STRINGCMD)`|

|Operator|`#TODO` |
|--------|--------|
|`#`     |**Keep**|

---

# FISH
|Command                                                             |Description                                                          |
|--------------------------------------------------------------------|---------------------------------------------------------------------|
| [`builtin`](https://fishshell.com/docs/current/cmds/builtin.html") |Run a builtin command                                                |
| [`command`](https://fishshell.com/docs/current/cmds/command.html") |Run a program                                                        |
|    [`eval`](https://fishshell.com/docs/current/cmds/eval.html")    |Evaluate the specified commands                                      |
|    [`exec`](https://fishshell.com/docs/current/cmds/exec.html")    |Execute command in current process                                   |
|  [`source`](https://fishshell.com/docs/current/cmds/source.html")  |Evaluate contents of file                                            |
|    [`psub`](https://fishshell.com/docs/current/cmds/psub.html")    |Perform process substitution                                         |
|                                                                    |                                                                     |
|      [`cd`](https://fishshell.com/docs/current/cmds/cd.html")      |Change directory                                                     |
|                                                                    |                                                                     |
|     [`set`](https://fishshell.com/docs/current/cmds/set.html")     |Display and change shell variables                                   |
|                                                                    |                                                                     |
|     [`not`](https://fishshell.com/docs/current/cmds/not.html")     |Negate the exit status of a job                                      |
|     [`and`](https://fishshell.com/docs/current/cmds/and.html")     |Conditionally execute a command                                      |
|      [`or`](https://fishshell.com/docs/current/cmds/or.html")      |Conditionally execute a command                                      |
|                                                                    |                                                                     |
|   [`begin`](https://fishshell.com/docs/current/cmds/begin.html")   |Start a new block of code                                            |
|     [`end`](https://fishshell.com/docs/current/cmds/end.html")     |End a block of commands                                              |
|                                                                    |                                                                     |
|[`function`](https://fishshell.com/docs/current/cmds/function.html")|Create a function                                                    |
|  [`return`](https://fishshell.com/docs/current/cmds/return.html")  |Stop the current inner function                                      |
|                                                                    |                                                                     |
|      [`if`](https://fishshell.com/docs/current/cmds/if.html")      |Conditionally execute a command                                      |
|    [`else`](https://fishshell.com/docs/current/cmds/else.html")    |Execute command if a condition is not met                            |
|                                                                    |                                                                     |
|  [`switch`](https://fishshell.com/docs/current/cmds/switch.html")  |Conditionally execute a block of commands                            |
|    [`case`](https://fishshell.com/docs/current/cmds/case.html")    |Conditionally execute a block of commands                            |
|                                                                    |                                                                     |
|     [`for`](https://fishshell.com/docs/current/cmds/for.html")     |Perform a set of commands multiple times                             |
|   [`while`](https://fishshell.com/docs/current/cmds/while.html")   |Perform a command multiple times                                     |
|   [`break`](https://fishshell.com/docs/current/cmds/break.html")   |Stop the current inner loop                                          |
|[`continue`](https://fishshell.com/docs/current/cmds/continue.html")|Skip the remainder of the current iteration of the current inne      |
|                                                                    |                                                                     |
|      [`fg`](https://fishshell.com/docs/current/cmds/fg.html")      |Bring job to foreground                                              |
|      [`bg`](https://fishshell.com/docs/current/cmds/bg.html")      |Send jobs to background                                              |
|    [`jobs`](https://fishshell.com/docs/current/cmds/jobs.html")    |Print currently running jobs                                         |
|  [`disown`](https://fishshell.com/docs/current/cmds/disown.html")  |Remove a process from the list of jobs                               |
| [`suspend`](https://fishshell.com/docs/current/cmds/suspend.html") |Suspend the current shell                                            |
|    [`exit`](https://fishshell.com/docs/current/cmds/exit.html")    |Exit the shell                                                       |
|    [`trap`](https://fishshell.com/docs/current/cmds/trap.html")    |Perform an action when the shell receives a signal                   |