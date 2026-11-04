# This is a base project template

Use the contents of scd files as examples of how to write your own synths and
effects.

all the names and arguments are resolved automatically and stored in the program
context for it to fill the selection menues.

F2 compiles these files with the `sclang` of your SuperCollider install when the
project opens and each time you save one of them, and writes that context to
`f2_context_full.json`.

The synths here end their envelopes with `doneAction: 2`, which frees the node.
F2 keeps a preset's voices as persistent nodes and does not respawn one, so a
voice of these synths falls silent the first time its envelope runs to its end —
for the gate-less drums of `drumkit.scd`, right when the voice pool is built.
Write your own with `doneAction: 0`, on `gate` (see *Writing Synths for f2* in
F2's README).

They also call `~mkTel` with a `tel_bus` argument. Nothing in F2 reads what that
call writes, so in a synth you write, keep the call or drop it with the argument:
the sound is the same.
