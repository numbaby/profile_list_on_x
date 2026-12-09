# Your Ambition is your Agent's Bottleneck.

> 作者：Addy Osmani（@addyosmani）
> 身份：Claude Code @anthropicai
> 发布：2026-12-02
> 原文：https://x.com/addyosmani/status/2128026328871952420
> 形式：X Article（长文）· 点赞 12,331 / 转发 1,752 / 评论 514 / 浏览 4,609,048
**The 10-100x more ambitious version of your goals may be more achievable with today's models than you think**. You may be holding yourself back. That's because you need to overcome not just your own but also the model's estimate of its capabilities. If you do, you will rarely be blocked by its ability to do the work; you'll be blocked by the need to verify it, make decisions about it, or kill it. So the essay is mostly about these.

## The engine and the motor

Starting around 1900, US factories began swapping steam engines for electric motors. But many kept the old layout which was line shafts and belts running through the building and multiple floors to keep every machine close to a shaft. Productivity didn't change much!

It wasn't until the 1920s that factories were widely built around the motor (one per machine), single stories, and layouts designed for the workflow. The economic historian Paul David uses this example in his 1990 paper The Dynamo and the Computer to explain why computers were also failing to turn up in productivity stats.


> *[原文图片 1](https://pbs.twimg.com/media/HYgcqgoaQAA0CLq.jpg)*

If you put a new motor in the same building as the old engine, you get the same old results.

The common take is about process. David's explanation is partly economic: it often didn't pay to replace a plant that still worked. The factory owners weren't stupid. But I think there's a lesson about courage here for us, because trying a new design now costs far less than rebuilding a factory. Swapping the engine still feels like the obvious choice, and a completely new design still feels unreasonable. Every week, I see teams do the same with agents: "We'll get a 3x speedup, this is going to take 30 days instead of 90." They keep the same plan, same three features, but faster. They give the agent the same small task they'd give an intern, and judge it by its performance on that.

Astro Teller, who runs X, Alphabet's moonshot factory, has been saying for years that a 10x improvement is often easier than a 10% one. A 10% improvement is in the same framework, but a 10x is a different framework. There was a time when this was advice for a few moonshot teams. It's now normal for any team building a product. So the essay says plainly: be more ambitious than feels reasonable with agents. Often, you can get the 10x or 100x version of your goal with today's models, but both you and the model think it won't work. We'll explore why and what you have to build to make sure it doesn't end up as scaled-up slop.

10x production is easy these days, but I'd say 10x validated production is the goal now. By validation, I mean doing well on three things: verifying that the work is right, deciding whether it's worth shipping and killing it when it isn't. colleague Felix Rieseberg's essay, [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/))

## You're usually the limiting factor

There's a pattern I've seen dozens of times. Someone asks an agent to do something small, benign and bounded. The agent does well, so they feel good and ask it to do another small, benign task. Six months later, they describe the agent as "good for small stuff." **Your agent is only 'good for small stuff' because that's all you've asked it to do.**

We tend to hobble our agents by being under ambitious with the tasks we give them. **The job we give an agent is the ceiling for what we can discover about its ability.** If we only ever ask for something small, we won't discover the ability to build the more ambitious features or products. If we don't try to discover that ability, it looks like it doesn't exist.


> *[原文图片 2](https://pbs.twimg.com/media/HYgdotjaQAEechp.png)*

Pretend your agent is a superintelligence. It doesn't matter if you believe it's true, just run that superintelligent version of the task. If you assume they have super intelligence (whether you believe that or not), more often than not they can surprise you at what they can complete.

The model's own estimates are another thing to watch out for. Models learned what work is from humans, so at times they just recite our memory of how long things take. The same inheritance makes models modest about scope. Sometimes it's an intelligent thing to do, but often it's just the reflex of cautious humans who wrote the texts they learned from. You should push models further than even they might suggest they can go. So there are two estimates to get past both yours and the model's. Give the agent the bigger goal, guardrails, and a clear definition of done. Don't script the steps. Let a real thought out check help decide.

## Slop also scales

This subject is awkwardly symmetric: any factor that reduces the cost of getting things right also reduces the cost of getting things wrong - and, actually, more than reduces it, because no one is validating anything. There is plenty of evidence that slop is now 1000x cheaper to build than it was two years ago.

Ambition sets the target you're after and verification helps the agent know how well its reached it.

In fact, we've seen this before. It was some decades after the invention of the printing press that books became cheap, but it took the same amount of time for confident gibberish to also become cheap. And then it took another couple centuries to build the infrastructure for validating good books (editors, trustworthy publishers, eventually peer-reviewed scientific publications) — the bottleneck moved from production to validation.


> *[原文图片 3](https://pbs.twimg.com/media/HYgdzgya8AAhK0Q.jpg)*

For product teams, validation means more than the tests passing:


> *[原文图片 4](https://pbs.twimg.com/media/HYgUsgEaQAAgtL7.png)*

Many of the "AI just produces slop" complaints I hear are from orgs who don't have a spec for what "good" is, so there's nothing to check the result against and the model guesses.

If an agent wrote fifty reasonable-looking features for you, how many of those would you be able to ship to production this Friday and say "this is my product, I stand by it"? Not fifty. That's your real velocity.

## The ladder: 2x, 5x, 10x, 100x

When I get asked how to be more ambitious, I ask the person to choose a multiplier. Not as a productivity statement, but as a question: if this was 2x, 5x, 10x or 100x cheaper to make, what would I do? What is helpful about using multipliers is that they break at different points. 


> *[原文图片 5](https://pbs.twimg.com/media/HYgd-VRaEAAQml3.jpg)*

You can't get to 5x if you just double down on the 2x approach. You have to change something. What that something is is a sign of where the bottleneck actually is.


> *[原文图片 6](https://pbs.twimg.com/media/HYgU7EvaIAAYfgh.png)*

The bottleneck column is really a plot of the next few years of software. Two rows line up with Felix's framing: 2x (doing the same thing faster) is his Speed, and 100x (asking different questions) is close to his Range.

**Every zero is a new bottleneck to go hunt. Ambition is the habit of finding the bottleneck.**

A few takeaways from the table above:


- Most people I talk to are at 2x but they think they're at 10x. I don't mean this as a criticism. 2x is real and important, and that's where everyone starts. But if a team is at 2x but thinks they're at 10x, they'll never build the verification needed to be at 10x, then conclude that AI just produces slop.
- Start with the hardest version you can check. You can skip rungs, but you can't skip the checks. A team that jumps straight to twenty experiments but doesn't have a way to coordinate them will get eaten alive by coordination problems. A team that tries 10x but doesn't have automated validation will get eaten alive by review problems.
- The top two rows are the product world. 2x and 5x are just a faster pair of hands. At 10x, the plan changes. At 100x, the company changes. It's a product problem, not an engineering problem.

## Why not tomorrow?

When people talk about ambitious things, it usually translates to a "respectable" discount. "With AI, we can build this in 30 days instead of 90." Everyone nods. It sounds ambitious, but it's usually a 3x efficiency gain on a human-typing approach, and nobody questions why it can't be done in three days.

Estimates are a recollection of the past. Everything you've ever heard about "how long something takes" is a series of stories based on how many sprints it took to do the same thing before, which were based on how long it takes a human to type. But if implementation costs go down, your estimates don't update automatically; they just get discounted.

Here's an exercise you can use on any individual estimate. Take the estimate and divide by 30: three months becomes three days, three weeks becomes tomorrow. Don't commit to this estimate, instead ask yourself "what would it take to make this happen by (date)?" Write down all the answers, and notice that they fall into three categories:


> *[原文图片 7](https://pbs.twimg.com/media/HYgVFTkbcAAIiaT.png)*

Let's take a very boring example: adding SSO to support enterprise customers. The project is scoped for a quarter. Divided by 30, it's clear that the development portion isn't the constraint - an agent can have a working integration with a test IdP in a day. The real constraints are security review and coordination with your enterprise customers' IT admins. You can start on those today. The assumed constraint is a two-round design doc process, designed for a feature you couldn't prototype. The missing verification is automated tests against real IdP sandboxes. It might take two weeks instead of three days, but it definitely isn't a quarter, and now you know why.

The Empire State Building took about thirteen months to build. In fact, the steel framework went up several floors a week. That wasn't because of some super-human engineering feat; it was because the entire project was designed for speed. Materials were carefully timed to arrive on-site when they were needed. Components were pre-cut and designed for a fast assembly. Work was coordinated so that workers weren't waiting on each other. **Speed was a property of the plan, not of the people.**


> *[原文图片 8](https://pbs.twimg.com/media/HYgeGXTbwAAgG4O.png)*

A few caveats. First, don't see this as a commitment; it's an experiment. Try the "tomorrow" version under the radar. At minimum, it will show you where the three weeks of work was. It's better than you can hope for with most estimates. Second, remember that speed matters because of what it means. If you can ship in a day instead of a month, you'll have a month of real users, not a month of speculating.

Speed isn't the point. It gets you evidence sooner, so you can decide sooner what to keep and what to kill.

## Product ambition 1: Clear out your agreed-upon backlog

All product teams have a backlog. The backlog is a prioritized list of items that have been specified, estimated, and agreed upon. Your backlog is a list of things you already decided were worth doing, and then didn't. It was a capacity issue, and that capacity changed.

Instead of asking "which three can we do next?", the ambitious question is "what would it take to ship the top fifty items on our backlog in a month?" Once you really think about it, you'll see a lot of things that stand in the way of next month's top fifty. Fifty code reviews. Vague specifications ("improve onboarding"). Conflicting requirements. Customers who can't absorb fifty changes. None of these are "write the code."


> *[原文图片 9](https://pbs.twimg.com/media/HYgeNnnaoAAOJR4.png)*

Try organizing your backlog by priority, but also by risk and verification.


> *[原文图片 10](https://pbs.twimg.com/media/HYgVLenaUAATz-A.png)*

So much of the backlog is the top left. Teams often go years without working on it because it feels too small to bring up in sprint planning. Many companies try to make up for it with a yearly "fixit week". But with agents and good verification you can make this a nightly habit. The point isn't to ship 50 things for the sake of it. It's to let good verification carry the 45 routine ones, so your judgment goes to the 5 that need it.

## Product ambition 2: Experiment 20 times, don't argue once

We've all been here: a meeting to decide on a new onboarding UX, where there are three ideas under consideration. The designer has created two wireframes, and a senior leader has a hard belief in the third. Four meetings over three weeks end with a decision to ship one of the three. The next sprint is spent building that one, and we never find out if the other two ideas would have been better.

This model made sense when it took a sprint to build a variant. It makes less sense when it takes an afternoon. When build time < meeting time, don't have the meeting.

It's embarrassing to learn, but Ronny Kohavi, who ran personalization at Amazon and Microsoft, says that more than half of the changes Amazon tested didn't move the metrics they were trying to move. And these were changes that had already passed the prioritization filter.[ Booking.com](https://booking.com/) took this level of humility and embedded it in their product culture. As their engineers describe it, they're running over a thousand tests at any given time.

But we aren't all[ Booking.com](https://booking.com/). In the past, this was a good enough answer. But now that build time is no longer the constraint, the only legitimate objection is "but you probably don't have enough traffic to run twenty different A/B tests". Which is true. So don't. But test in a funnel. Use a cheaper test at each stage:


- Build ten real prototypes, not wireframes. They should be real code, with a working UI, real backend interactions, running in a sandbox.
- Dogfood all ten for a day. Chances are you'll kill five of them, and probably for reasons you wouldn't have imagined from the wireframes.
- Run five real-user tests for each of the remaining. The classic Jakob Nielsen wisdom that you find most usability problems when you test five users still holds up, though he has always been more focused on the cheap iterations than the number five.
- Test the final two or three with a fake-door or small cohort test and track early metrics.
- A/B test the final one against the current version, with the traffic you have.

> *[原文图片 11](https://pbs.twimg.com/media/HYgeaPLbMAATQGc.png)*

Most ideas get cut at the top, in the dogfooding and five-user-test stage. You're not a spec-writer anymore. You're designing the test funnel, setting the thresholds and success criteria. The prototype is your spec. The learning log becomes your PRD.

## Product ambition 3: Build what you don't know

Product orgs often have a list of possible features they might do in the future. Should we have a public API? Should we build a mobile app? Three of our competitors have done a Slack integration, so should we?

It sits in the planning docs for months or years. In the past, the cost of discovery was nearly equal to the cost of commitment. So we made decisions by arguing and analogizing. "Competitor X has this, so we should do this too." Analogy, not data. They're going all-in for their users. But now, the cost of discovery is almost zero. Just build a decent guess, flag it, show it to the users who asked for it, and you know a week later.

Being cheap to build means being cheap to know. Now, for the real counter and counter-counter-argument: being cheap to build does not mean being cheap to maintain. Every feature you build, you're also adding support ticket volume, documentation, edge cases, security exposure, and one more thing that your users are going to ignore. It's rare for a product to be expensive to build, but it's common for a product to be expensive to maintain. That means that any organization that builds everything that's cheap to build is quickly going to be left with a bunch of features, a bunch of confusion, and a bunch of incomprehensible product.

Code is cheap. Promises aren't.

Here's a path forward that explicitly distinguishes between build for learning and build for maintaining:


- Put your metrics upfront: "If 15% of requesters are actively using this weekly after 30 days, we'll keep it." Document the metric. Date it. Before you launch.
- Put a kill date on it: "If we don't keep it by [date], it gets killed." And by default, it gets killed. If you've planned for it, killing is cheap too.
- Minimize blast radius: Mark it, put it in a cohort, label it "experimental," make it explicit.
- Celebrate the kill: Teller's lab at X is famous for incentivizing people to kill their own ideas early, rather than the norm across companies of quietly frowning on it. If killing is a career-impacting activity, nobody is going to really run an experiment.

## Product ambition 4: The next product, the next business

In 1985, Intel was in a deep hole. Their core business – the memory chip market they'd started in – was becoming a commodity, an unprofitable death spiral. So Andy Grove asked Gordon Moore the question that is now management legend: if we got fired, and the board hired a new CEO, what would they do? Moore answered instantly: they'd get out of the memory business. Grove then said basically, "why don't we just get up from our desks, walk out of the room, come back in, and do that?"

And that's how Intel became a microprocessor business. That's the 100x question: what would a new team in your market build? Not another feature – but a new product if you started today?


> *[原文图片 12](https://pbs.twimg.com/media/HYgekgkbEAASg2b.png)*

Look at the internal tools that are secretly products (Slack started as a chat tool for a failing game studio, Basecamp as a project tool for a web design agency), and at the workarounds your customers run around you: the Monday CSV export, the Zapier automation, the intern manually porting data between your product and the other one. Every workaround is a half-assed product someone really needed.

And look at the startup that'd run you out of town. Imagine you were a startup today. How'd you pitch the company that'd take you out of business? Imagine that startup had a small team, and AI agents built into the core. Now imagine what that startup's early prototype would look like. Not a strategy slide deck, but a piece of code that you prototype over a few weeks, with one or two engineers. Run that up against your product and see what you learn. If you learn that someone could build a better product, that's the single most important thing you learn this year. It's way better to learn that than to watch someone's launch. Build the company that'll replace you before someone else does.

Obviously you can fool yourself here. It's still hard work to do the expensive parts: distribution, trust, sales, support, and a thousand other judgment calls on what not to build. Building was never the only hard part. Now it's a much smaller one. Now, you don't have to raise money or spin up a division to explore if a new idea is worth the expensive parts.

## What actually stops you at 10x and 100x

As building gets cheaper, the constraint moves to verifying the work, deciding what deserves to ship, and killing what doesn't. Agents can help with all three, but people still own the judgment. This is the factory floor we opened with. Spin up the motor, leave the floor alone, and here's where you run into the walls.


> *[原文图片 13](https://pbs.twimg.com/media/HYgVTVxa8AAW9nq.png)*

Lean manufacturing has a great phrase for the second row: "inventory". The stuff that's done, but hasn't shipped yet. Not a great thing to leave sitting there, not going anywhere, until it expires. Many of the teams taking this path are about to find out they're actually operating a warehouse.


> *[原文图片 14](https://pbs.twimg.com/media/HYgez_Vb0AA1EQu.png)*

The row I think about most is the last one. When it was expensive to build, scarcity did a lot of our decision-making for us. It made sense that we didn't build everything. Now we don't have to rely on scarcity. We need new ways to force discipline, and they're all rooted in humans with judgment, and the guts to use it.

The stuff you choose not to build is the product.

## Earning each zero


> *[原文图片 15](https://pbs.twimg.com/media/HYgVZINagAAUlFb.png)*

Track one signal for each constraint: revert rate for verification, time from evidence to decision for deciding, and the share of missed-threshold experiments you actually kill on time for killing. 

Revert rate is your slop meter, so watch it first. 


> *[原文图片 16](https://pbs.twimg.com/media/HYgfJm-awAAWY1W.jpg)*

If you're adding a zero and the revert rate is climbing, go back a level and build the checks you skipped. **Only add zeros as fast as your checks can keep up.**

## Keep an impossible list

Keep an IMPOSSIBLE.md in your repo: what your agent tried and failed at, with the task, the prompt, the context and the check that failed. When someone asks you, "but can the AI really make the leap?", the best thing you can say is your impossible list and how your list has evolved. Models are changing every few months. If someone says confidently "this agent can't do X" it's likely that in three months they will be wrong. The next time you re-run your impossible list, try a better input and a better check, because many things that are impossible are simply underspecified.

Your impossible list tests both estimates, yours and the model's, against what actually happened. As models and your checks improve, rerun it and let your ambition rise with the results.

Some prompts I'd use to push a plan:


> *[原文图片 17](https://pbs.twimg.com/media/HYgbRZJbcAA0XrI.png)*

## Move the machines

**Pick a project soon, ideally one you've been putting off because it seems too big.** Take the estimate and divide it by a number like 30. Then ask what would have to be true to hit that date. Write down everything in the way. 

Start on those today. Some of it will be there because building used to be slow. Try the project without those steps. The rest will be checks you don't have yet. Build those first. Then give the agent the goal, along with guardrails, a clear definition of done and a way to check its work. See how far it gets.

**If it works, try something bigger! If it doesn't, find out why. **

Maybe the goal was vague, the checks were missing or the model can't do it yet. Fix what you can, add the rest to IMPOSSIBLE.md, and try again when the next model comes out. Keep an eye on your revert rate, how long decisions take, and whether you kill things on time. If reverts start climbing, fix your checks before you add another zero.

Electric motors helped factories, but many still had layouts built around the old shafts. To get more out of the motors, they had to move the machines.

Your plan was probably made when building was expensive. **Before you ask an agent to do it faster, ask if you'd still make the same plan today. If you wouldn't, start there.**

*I know I'm writing this from the perspective of someone at an AI lab and most folks have to think about a token budget. I'm not suggesting you burn through these. Pick one ambitious task on your existing plan that would teach you most about what your agent can do and start there.  *


> *[原文图片 18](https://pbs.twimg.com/media/HYg8-c4bcAAYTQJ.png)*

