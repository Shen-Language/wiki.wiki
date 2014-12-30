## Load Order

KLambda files should be loaded in the following order:

 * toplevel.kl
 * core.kl
 * sys.kl
 * sequent.kl
 * yacc.kl
 * reader.kl
 * prolog.kl
 * track.kl
 * load.kl
 * writer.kl
 * macros.kl
 * declarations.kl
 * types.kl
 * t-star.kl

## Entry Point

The entry point to the Shen REPL is the `shen.shen` function in Shen 9.0 and later, and `shen-shen` in Shen versions up to 8.0.
