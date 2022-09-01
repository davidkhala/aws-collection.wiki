# Dynamo

## usage metrics
Request unit sizes (for on-demand tables)
- One read request unit = one strongly consistent read, or two eventually consistent reads, for items up to 4 KB in size.
- Transactional read requests require two read request units to perform one read for items up to 4 KB.
- One write request unit = one write, for items up to 1 KB in size.
- Transactional write requests require two write request units to perform one write for items up to 1 KB.

