# Recovery Manager
Transaction provides 4 properties, ACID : Atomicity, Consistency, Isolation, Durability.
Recovery Manager provides atomicity and durability.

# 1. ARIES
ARIES algorithm is performed in three phase : analysis, redo, and undo.

# 2. Analysis-pass
In the analysis-pass, winners and losers are distinguished.
Winners are transactions that match the pair of begin and commit or rollback logs.
Losers are transactions that only have begin log.

# 3. Redo-pass
In the redo-pass, redo about all the logs. (winners and losers)
If page LSN correspending the log is greater than LSN of the log, consider-redo.

# 4. Undo-pass
In the undo-pass, undo about the logs about losers.
About all the logs about losers, write new compensate log.

# 5. Implementation
Pseudo-code of my implementation about ARIES is as follows.

```
RECOVERY() :
    ANLS_PASS()
    REDO_PASS()
    UNDO_PASS()

ANLS_PASS() :
    for each log in logfile :
        if log.type = BEGIN :
            losers.insert(log.trx_id)
        else if log.type = COMMIT or ROLLBACK :
            losers.erase(log.trx_id)
            winners.erase(log.trx_id)

REDO_PASS() :
    for each log in logfile :
        if log.type = UPDATE or COMPENSATE :
            page = READ_PAGE(log.table_id, log.page_num)
            if log.LSN > page.page_LSN :
                page + offset := log.new_image
                page.page_LSN := log.LSN
                WRITE_PAGE(log.table_id, log.page_num)
            else :
                UNPIN_PAGE(log.table_id, log.page_num)

UNDO_PASS() :
    to_undo := { x.last_LSN | x is loser }
    while to_undo is not empty :
        undo_LSN := EXTRACT_MAX(to_undo)
        undo_trx_id := { trx_id | trx_table[trx_id].last_LSN = undo_LSN }
        undo_log = READ_LOG(undo_LSN)
        if (undo_log.type = UPDATE or COMPENSATE) :
            WRITE_LOG(undo_trx_id, COMPENSATE)
            page = READ_PAGE(log.table_id, log.page_num)
            page + offset := log.old_image
            page.page_LSN := new_log.LSN
            WRITE_PAGE(log.table_id, log.page_num)
            if (undo_log.type = UPDATE) :
                to_undo.insert(undo_log.prev_LSN)
            if (undo_log.type = COMPENSATE) :
                to_undo.insert(undo_log.next_undo_LSN)
        if (undo_log.type = BEGIN) :
            WRITE_LOG(undo_trx_id, ROLLBACK)
```

# 6. Simple Test

```
# logmsg.txt
[ANALYSIS] Analysis pass start.
[ANALYSIS] Analysis pass end. Winner: 1 2 3 4 5 6 7 8, Loser:
[REDO] Redo pass start.
LSN 28 [BEGIN] Transaction id 1
LSN 56 [BEGIN] Transaction id 2
LSN 84 [BEGIN] Transaction id 3
LSN 112 [BEGIN] Transaction id 4
LSN 140 [BEGIN] Transaction id 5
LSN 168 [BEGIN] Transaction id 6
LSN 196 [BEGIN] Transaction id 7
LSN 224 [BEGIN] Transaction id 8
LSN 252 [UPDATE] Transaction id 2 redo apply
LSN 434 [UPDATE] Transaction id 2 redo apply
LSN 638 [UPDATE] Transaction id 2 redo apply
LSN 860 [UPDATE] Transaction id 2 redo apply
LSN 1058 [UPDATE] Transaction id 2 redo apply
LSN 1230 [UPDATE] Transaction id 2 redo apply
LSN 1412 [UPDATE] Transaction id 2 redo apply
LSN 1640 [UPDATE] Transaction id 2 redo apply
LSN 1848 [UPDATE] Transaction id 2 redo apply
LSN 2002 [UPDATE] Transaction id 2 redo apply
LSN 2168 [UPDATE] Transaction id 2 redo apply
LSN 2336 [UPDATE] Transaction id 2 redo apply
LSN 2476 [UPDATE] Transaction id 2 redo apply
LSN 2696 [UPDATE] Transaction id 2 redo apply
LSN 2880 [UPDATE] Transaction id 2 redo apply
LSN 3028 [UPDATE] Transaction id 2 redo apply
LSN 3220 [UPDATE] Transaction id 2 redo apply
LSN 3436 [UPDATE] Transaction id 2 redo apply
LSN 3586 [UPDATE] Transaction id 2 redo apply
LSN 3738 [UPDATE] Transaction id 2 redo apply
LSN 3922 [UPDATE] Transaction id 2 redo apply
LSN 4136 [UPDATE] Transaction id 2 redo apply
LSN 4314 [UPDATE] Transaction id 2 redo apply
LSN 4530 [UPDATE] Transaction id 2 redo apply
LSN 4670 [UPDATE] Transaction id 2 redo apply
LSN 4854 [UPDATE] Transaction id 2 redo apply
LSN 5088 [UPDATE] Transaction id 2 redo apply
LSN 5230 [UPDATE] Transaction id 2 redo apply
LSN 5386 [UPDATE] Transaction id 2 redo apply
LSN 5618 [UPDATE] Transaction id 2 redo apply
LSN 5836 [UPDATE] Transaction id 2 redo apply
LSN 6010 [UPDATE] Transaction id 2 redo apply
LSN 6186 [UPDATE] Transaction id 2 redo apply
LSN 6368 [UPDATE] Transaction id 2 redo apply
LSN 6528 [UPDATE] Transaction id 2 redo apply
LSN 6762 [UPDATE] Transaction id 2 redo apply
LSN 6976 [UPDATE] Transaction id 2 redo apply
LSN 7178 [UPDATE] Transaction id 2 redo apply
LSN 7406 [UPDATE] Transaction id 2 redo apply
LSN 7594 [UPDATE] Transaction id 2 redo apply
LSN 7814 [UPDATE] Transaction id 2 redo apply
LSN 7972 [UPDATE] Transaction id 2 redo apply
LSN 8188 [UPDATE] Transaction id 2 redo apply
LSN 8408 [UPDATE] Transaction id 2 redo apply
LSN 8550 [UPDATE] Transaction id 2 redo apply
LSN 8710 [UPDATE] Transaction id 2 redo apply
LSN 8942 [UPDATE] Transaction id 2 redo apply
LSN 9136 [UPDATE] Transaction id 2 redo apply
LSN 9278 [UPDATE] Transaction id 2 redo apply
LSN 9422 [UPDATE] Transaction id 2 redo apply
LSN 9628 [COMMIT] Transaction id 2
LSN 9656 [UPDATE] Transaction id 4 redo apply
LSN 9852 [UPDATE] Transaction id 6 redo apply
LSN 10070 [UPDATE] Transaction id 6 redo apply
LSN 10294 [UPDATE] Transaction id 6 redo apply
LSN 10516 [UPDATE] Transaction id 6 redo apply
LSN 10682 [UPDATE] Transaction id 6 redo apply
LSN 10912 [UPDATE] Transaction id 6 redo apply
LSN 11056 [UPDATE] Transaction id 6 redo apply
LSN 11284 [UPDATE] Transaction id 8 redo apply
LSN 11432 [UPDATE] Transaction id 4 redo apply
LSN 11632 [UPDATE] Transaction id 4 redo apply
LSN 11830 [UPDATE] Transaction id 4 redo apply
LSN 12050 [UPDATE] Transaction id 1 redo apply
LSN 12210 [UPDATE] Transaction id 7 redo apply
LSN 12390 [UPDATE] Transaction id 7 redo apply
LSN 12566 [UPDATE] Transaction id 7 redo apply
LSN 12792 [UPDATE] Transaction id 7 redo apply
LSN 13004 [UPDATE] Transaction id 7 redo apply
LSN 13150 [UPDATE] Transaction id 3 redo apply
LSN 13336 [COMPENSATE] next undo lsn 4294967200
LSN 13572 [COMPENSATE] next undo lsn 4294967226
LSN 13724 [COMPENSATE] next undo lsn 84
LSN 13918 [COMPENSATE] next undo lsn 20
LSN 14156 [COMPENSATE] next undo lsn 54
LSN 14330 [COMPENSATE] next undo lsn 86
LSN 14560 [COMPENSATE] next undo lsn 124
LSN 14792 [COMPENSATE] next undo lsn 4294967208
LSN 15018 [ROLLBACK] Transaction id 3
LSN 15046 [ROLLBACK] Transaction id 5
LSN 15074 [ROLLBACK] Transaction id 6
LSN 15102 [UPDATE] Transaction id 8 redo apply
LSN 15330 [UPDATE] Transaction id 4 redo apply
LSN 15496 [UPDATE] Transaction id 4 redo apply
LSN 15660 [UPDATE] Transaction id 4 redo apply
LSN 15828 [COMPENSATE] next undo lsn 4294967176
LSN 16004 [UPDATE] Transaction id 1 redo apply
LSN 16234 [UPDATE] Transaction id 1 redo apply
LSN 16378 [COMPENSATE] next undo lsn 4294967266
LSN 16550 [COMPENSATE] next undo lsn 54
LSN 16724 [COMPENSATE] next undo lsn 112
LSN 16952 [COMPENSATE] next undo lsn 4294967208
LSN 17158 [COMPENSATE] next undo lsn 4294967224
LSN 17366 [COMPENSATE] next undo lsn 112
LSN 17570 [COMPENSATE] next undo lsn 4294967288
LSN 17724 [COMPENSATE] next undo lsn 22
LSN 17944 [UPDATE] Transaction id 1 redo apply
LSN 18178 [COMPENSATE] next undo lsn 102
LSN 18412 [COMPENSATE] next undo lsn 4294967218
LSN 18596 [COMPENSATE] next undo lsn 4294967236
LSN 18784 [UPDATE] Transaction id 1 redo apply
LSN 18990 [COMPENSATE] next undo lsn 24
LSN 19204 [COMPENSATE] next undo lsn 106
LSN 19446 [COMPENSATE] next undo lsn 4294967172
LSN 19598 [COMPENSATE] next undo lsn 18
LSN 19836 [COMPENSATE] next undo lsn 28
LSN 20004 [ROLLBACK] Transaction id 4
LSN 20032 [ROLLBACK] Transaction id 1
LSN 20060 [ROLLBACK] Transaction id 7
LSN 20088 [UPDATE] Transaction id 8 redo apply
LSN 20288 [UPDATE] Transaction id 8 redo apply
LSN 20500 [UPDATE] Transaction id 8 redo apply
LSN 20734 [UPDATE] Transaction id 8 redo apply
LSN 20938 [UPDATE] Transaction id 8 redo apply
LSN 21156 [UPDATE] Transaction id 8 redo apply
LSN 21346 [UPDATE] Transaction id 8 redo apply
LSN 21490 [UPDATE] Transaction id 8 redo apply
LSN 21636 [UPDATE] Transaction id 8 redo apply
LSN 21820 [UPDATE] Transaction id 8 redo apply
LSN 22006 [UPDATE] Transaction id 8 redo apply
LSN 22218 [UPDATE] Transaction id 8 redo apply
LSN 22428 [UPDATE] Transaction id 8 redo apply
LSN 22636 [UPDATE] Transaction id 8 redo apply
LSN 22792 [UPDATE] Transaction id 8 redo apply
LSN 22940 [UPDATE] Transaction id 8 redo apply
LSN 23164 [UPDATE] Transaction id 8 redo apply
LSN 23374 [UPDATE] Transaction id 8 redo apply
LSN 23556 [UPDATE] Transaction id 8 redo apply
LSN 23714 [UPDATE] Transaction id 8 redo apply
LSN 23950 [UPDATE] Transaction id 8 redo apply
LSN 24178 [UPDATE] Transaction id 8 redo apply
LSN 24378 [UPDATE] Transaction id 8 redo apply
LSN 24562 [UPDATE] Transaction id 8 redo apply
LSN 24764 [UPDATE] Transaction id 8 redo apply
LSN 24910 [UPDATE] Transaction id 8 redo apply
LSN 25126 [UPDATE] Transaction id 8 redo apply
LSN 25324 [UPDATE] Transaction id 8 redo apply
LSN 25498 [UPDATE] Transaction id 8 redo apply
LSN 25700 [UPDATE] Transaction id 8 redo apply
LSN 25910 [UPDATE] Transaction id 8 redo apply
LSN 26076 [UPDATE] Transaction id 8 redo apply
LSN 26242 [UPDATE] Transaction id 8 redo apply
LSN 26424 [UPDATE] Transaction id 8 redo apply
LSN 26584 [UPDATE] Transaction id 8 redo apply
LSN 26814 [UPDATE] Transaction id 8 redo apply
LSN 26976 [UPDATE] Transaction id 8 redo apply
LSN 27186 [UPDATE] Transaction id 8 redo apply
LSN 27326 [UPDATE] Transaction id 8 redo apply
LSN 27498 [UPDATE] Transaction id 8 redo apply
LSN 27652 [UPDATE] Transaction id 8 redo apply
LSN 27838 [UPDATE] Transaction id 8 redo apply
LSN 27982 [UPDATE] Transaction id 8 redo apply
LSN 28210 [UPDATE] Transaction id 8 redo apply
LSN 28368 [UPDATE] Transaction id 8 redo apply
LSN 28534 [UPDATE] Transaction id 8 redo apply
LSN 28676 [UPDATE] Transaction id 8 redo apply
LSN 28824 [UPDATE] Transaction id 8 redo apply
LSN 29060 [COMMIT] Transaction id 8
[REDO] Redo pass end.
[UNDO] Undo pass start.
[UNDO] Undo pass end.
```