<!-- Posted October 6, 2026 at 1:52 PM (GMT). Source: LinkedIn export Rich_Media.csv -->

Intercom's AI agent starts at $0.99 per outcome. Zendesk's costs $2.00 per resolution on pay-as-you-go, and less if you commit up front.
It looks like a price comparison. It isn't really one, because the two companies don't agree on what "resolved" means.
Take one of the most common endings in AI support. The AI answers, and the customer just stops replying.
At Intercom, that's billable. Their docs count it as an outcome when the customer "does not request more help after Fin answers". If the customer comes back to the same conversation later asking for more help, the charge is reversed.
At Zendesk, going quiet isn't enough on its own. When the conversation ends, an LLM reads the transcript. If it confirms the request was resolved, you pay. If it can't, Zendesk calls it a contained resolution and it doesn't count against your resolution allowance.
I read both sets of billing docs side by side, and the price turned out to be the least interesting part. Three things matter more:
Who decides it was resolved. At Intercom, the customer's behaviour does: confirming, or not asking for more help. At Zendesk, the customer can't ask for more help either, and then an LLM reads the conversation and decides.
When they decide. Zendesk ends an email conversation 72 hours after the first email, and a messaging conversation 2 hours after the first message by default (you can ask for up to 72). I couldn't find a fixed cut-off in Intercom's docs, but it reverses the charge if the customer comes back to the same conversation for more help.
What a handoff is worth. Since 12 March 2026, Intercom bills a handoff to a human as an outcome if a Procedure you configured is meant to end that way. A handoff from a regular Workflow isn't billed.
Maybe contracts differ from the public docs, and I wouldn't call either approach dishonest. One trusts the customer's silence and refunds only if they come back for more help. The other adds an LLM check on top, which can only take a charge away, never add one. But until you've mapped your own conversations onto each definition, $0.99 vs $2.00 tells you very little.
It's like one restaurant billing you unless you send the plate back, and another that also checks the plate came back clean before it bills you.
In outcome pricing the price is a number. The definition is the product.
#ProductManagement #AIAgents #Pricing
