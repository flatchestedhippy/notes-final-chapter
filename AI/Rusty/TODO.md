

NOT DONE


```dataviewjs
function prune(items) {
    return Array.from(items).flatMap(t => {
        const children = prune(t.children ?? []);

        if (t.task && t.completed)
            return children;

        if (!t.task && !children.length)
            return [];

        return [{ ...t, children }];
    });
}

const roots = dv.current().file.lists
    .where(t => t.parent == null);

dv.taskList(prune(roots), false);
```

---

12/30/2026
- Days away from full autonomy including true self improvement
- [ ] Self monitoring update with rusty_update tool 🔺 
- [ ] 

12/29/2026
- [ ] CLI
	- [ ] create local storage folder.  ~/.rusty (need for winblows too)
	- [ ] cli has no memory access read/write currently. When should it if ever?
		- remembering how to do x like when it learns to build games in a good workflow, it could carry over that knowledge to bootstap dev on the next pc
	- [ ] output format is horrid (walls of text, etc.)

12/28/2026
- [ ] Tools
	- [x] ticket_preview ✅ 2026-12-30
		- creates the proper qa environment. Every feature should be viewable in a sandbox until its merged via merged_ticket
	- [x] ticket_merge () ✅ 2026-12-30
		- all dev team runs are in own git so not to pollute main. Only after qa review the code gets promoted to main
	- [ ] sandbox_cleanup
		- cleans up / removes sandboxes that are no longer needed (features declined or moved into main, etc.)
	- [ ] rusty_update
		- Can only be performed by rusty
		- Monitors via another model (memolio?)
		- Auto rollback if not responsive
	- [ ] ticket_reset
		- Copies the ticket to a new ticket (summary, deliverables, etc.). It does not include any post run time, etc.
		- Archives the existing ticket with a reference to the new ticket and a comment. 
- [ ] Core
	- [ ] Shinny new vm for Rusty
	- [ ] Monitoring to include space available for operations

12/27/2026
- is max always hit and an answer demanded? Compare! 

12/23/2026
- [x] establish integration & pattern ✅ 2026-12-27
	- rusty dev team
	- manager - watches over and validates the work
	- dev lead - first assigned work
	- dev - fallback worker
	- rusy dev team -> opencode -> rusty lead -> sandbox/private-branch -> qa -> approve -> branch on main -> PR -> live


12/20/2026
- Next:: 
	- [x] add inmem (DMA) to pipeline for exploratory testing of having always on in mem rusty initial cortex ✅ 2026-12-22
	- [x] Rusty 2nd loop - 3 sec ✅ 2026-12-27
		- if mem resident model not present, awaken

12/18/2026 Rusty 2.0
Maximize availability, responsiveness and intent recognition


TODO Rusty Next
- [x] FUN ✅ 2026-12-24
	- [x] Avatar Keith & William ✅ 2026-12-24
- [x] CLI ✅ 2026-12-23
	- exe instead of just script runner, proper cli
		- rusty chat
		- rusty perf (model) (PerfType.Coding)
		- rusty observe
		- rust (default to chat/code)
- [ ] Voice interaction
	- [ ] MED: 'wait, stop' --> check against local cpu model if evals to a stop request then kill the in-flight
		- will have in-memory 
	- [ ] Voice per Model
	- [ ] HIGH: CHAT-MODE Content handling during speech (dont read code, long docs, etc.)
	- [ ] voice: 'hold on' (auto ignore until say ok, lets continue)
		- avoids when getting interupted
- [ ] Core
	- [x] Development team
		- [x] integrate opencode, if decision just send through rusty existing pipelie
		- rusty team -> open code -> rusty dev 
	- [x] Need to be able to set context override by model to ensure will fit in GPU ✅ 2026-12-16
		- [x] Start with Kevin A (Developer) ✅ 2026-12-16
			- [x] Current context  causes 35%+ spillover to cpu and context utilization never goes very high. ✅ 2026-12-16
	- [x] CRIT: ✅ 2026-12-20
		- cancel request, next submit adds context or changes directions entirely
		- allow queued chat, for example i might say "hello" then start typing my question. I still want the greeting.
	- [x] Diary/Journal ✅ 2026-12-27
		- [x] Agent should write in a journal once at the end of each day. ✅ 2026-12-27
	- [ ] HIGH: proper dev/prod build
		- currently live service reads live configs during runtime
- [ ] GA / DNA
- [ ] Neural 
	- [ ] Start with poking routers
	- [ ] Now poke dem neurons!
- [ ] Custom Runner
	- tokens
	- context
	- real insight statuses
	- sep monitoring by rusty
- [ ] QOL
	- [x] HIGH: with voice i can interrupt and add context, add feature with chat (follow ups, etc) ✅ 2026-12-20
	- [x] MED: Allow user to scroll up if output being written to screen ✅ 2026-12-18
	- [x] Set context ON the model! ✅ 2026-12-23
	- [x] search chat not working (oh was never implemented) ✅ 2026-12-15
	- [ ] Private durable and non durable memory
	- [ ] Email (can already send and has own email)
		- [ ] let it read yahoo / google? Def yes but gotta think about this.
	- [x] Scheduling one off reminders ✅ 2026-12-23
		- remind me tomorrow at noon to xyz
	- [x] SMALL: output - copy/paste all and within code blocks ✅ 2026-12-23
- [x] Memory tool ✅ 2026-12-15
- [ ] Self log inspector
	- [ ] just log tmp file for now, output and have analyzed after each -- tool call limit reached often, what if it was higher, would work finish?
- [x] Tools
	- [x] LOTS (scheduled, email) ✅ 2026-12-24
- [ ] Memory Evolved
	- [ ] STM, LTM, OGM


