## Installation

    wget http://search.cpan.org/CPAN/authors/id/T/TE/TELS/graph/Graph-Easy-0.64.tar.gz
    tar -xzf Graph-Easy-0.64.tar.gz
    cd Graph-Easy-0.64
    perl Makefile.PL
    make test
    sudo make install
    PATH=$PATH:/opt/local/libexec/perl5.12/sitebin/graph-easy

## Examples

### Hello World

Execute:

    echo "[ Bonn ] -- car --> [ Berlin ], [ Ulm ]" | graph-easy

Output

    +--------+  car   +-----+
    |  Bonn  | -----> | Ulm |
    +--------+        +-----+
      |
      | car
      v
    +--------+
    | Berlin |
    +--------+

### Groups

    cat <<EOF | graph-easy                                                                                                         /Users/ssarnobat/sarnobat.git/src/grapheasy
    [Bonn] --> [Berlin]
    [Bonn] --> [Ulm]
    (West Germany
    [Bonn]
    [Ulm]
    )
    EOF

Output:

    + - - - - - - - -+
    ' West Germany   '
    '                '
    ' +------------+ '     +--------+
    ' |    Bonn    | ' --> | Berlin |
    ' +------------+ '     +--------+
    '   |            '
    '   |            '
    '   v            '
    ' +------------+ '
    ' |    Ulm     | '
    ' +------------+ '
    '                '
    + - - - - - - - -+