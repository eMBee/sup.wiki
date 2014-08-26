% SUP-TWEAK-LABELS(1) Sup User Manuel
% Sup was originally written by William Morgan <wmorgan-sup@masanjin.net> and is now developed and maintained by the Sup developers.
% April 9, 2012

# NAME

sup-tweak-labels - batch modification of message state already in index

# SYNOPSIS

sup-tweak-labels [*options*] source ...

# DESCRIPTION

Batch modification of message state for messages already in the index.

Supported source URI schemes can be seen by running "sup-add \--help".

# OPTIONS

-a *STRING*, \--add *STRING*
:   One or more labels (comma-separated) to add to every message from the specified sources (default: )

-r *STRING*, \--remove *STRING*
:   One or more labels (comma\-separated) to remove from every message from the specified sources, if those labels are present (default: )

-q *QUERY*, \--query *QUERY*
:   A Sup search query

# OTHER OPTIONS

-v, \--verbose
:   Print message ids as they're processed

-e, \--very-verbose
:   Print message names and subjects as they're processed

\--all-sources
:   Scan over all sources

-n, \--dry-run
:   Don't actually modify the index. Probably only useful with \--verbose

\--version
:   Show version information

-h, \--help
:   Show help message

# SEE ALSO

sup(1), sup-add(1)
