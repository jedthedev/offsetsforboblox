# luau_load detection

search for string `%s: bytecode type version mismatch (expected [%d..%d], got %d)`

you will land here: the call that passes the string

now just scrolll ~3 lines down: there is a call whose return value is compared to 1

so that sub address is the detection

obv dont take sub address as the full offset u gotta obv remove the sub then add 0x or just rebase it to 0x0 ig
