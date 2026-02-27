# Know Thyself: Using AI to Understand Your Natural Self at Work

## Purpose
Most of us operate at work with a blend of natural inclinations and accommodations, behaviors we've adopted to fit our environment, meet expectations, or avoid friction. Over time, the line between the two blurs. We lose track of which parts of our work style are authentically ours and which ones we're performing. 

This project documents an experiment: **can AI help you see that distinction more clearly?**

The goal isn't to let AI tell you who you are. It's to engage in a conversation and use AI as a mirror, one that can hold multiple reflections at once and show you the patterns you have yet to notice.

The hypothesis is simple. If you know your natural self better, you can:

1. **Build stronger teams** by hiring for the natural strengths that fill your accommodation gaps rather than duplicating your own profile
2. **Become a more effective contributor and colleague** by working in alignment with how you're actually wired
3. **Reduce burnout and exhaustion** by spending less energy accommodating and more energy leveraging natural strengths

This repo shares the process so others can try it themselves. The process can surface things about yourself you've been too busy to notice, which is the purpose. The end product is a concise, validated summary of who you naturally are.

## Process Summary and Key Prompts
1. **Select an AI tool.**

2. **Gather multiple assessments.** Collect 2-3 assessments of yourself. They can be any combination of behavioral, strengths, or personality assessments. The key is using more than one as each assessment captures a different dimension of who you are, and the overlaps between them reveal what's most reliably "you."

3. **Create an initial profile.**
>Pretend you are the world's pre-eminent leadership and career coach helping me better understand my natural working strengths. What are the most critical, evidence-based questions you must have answered to build an accurate profile of me?

>My career goals and working preferences include [insert content]. Use this to shape my profile.

>Once you have enough information, organize my profile into: natural strengths, what energizes me, what drains me, how I lead, how I make decisions, and blind spots.

>Save this profile as we will create a second profile for comparison.

4. **Create a separate profile using available assessments.** Upload available assessments and ask AI to synthesize a unified profile. This is where AI adds real value as it can cross-reference patterns across frameworks that would take hours to identify manually. 
>Build a second profile using the following assessments [upload assessments]. Pay particular attention to the distinction between my natural inclinations and the accommodations I make in a work context. Where do the assessments agree? Where do they reveal tension between who I naturally am and who I perform as? Flag meaningful deviations for discussion.

5. **Synthesize the profiles and stress test.** Compare profiles and create a unified profile. Ask questions designed to surface natural inclinations: what energizes me, what drains me, what I do without being asked, and where I'd be most fulfilled. Before proceeding to step 6, confirm the summary is accurate. This is your anchor for all downstream decisions. If anything feels off, keep the conversation going.
>Compare the two profiles. Return, as a list, the key overlaps and discrepancies.

>The framing of natural strengths vs. accommodations resonates with me. What questions can you ask me to sharpen the distinction between what I do naturally and what I've learned to do?

>Give me scenarios or trade-offs relevant to my field and career level to react to. I'll be more accurate showing you who I am than telling you. Then, use this information to update my profile.

>Review my responses. Where does my profile need to be updated? Ask me 3-5 more targeted questions to sharpen the areas where you're least confident.

>Based upon your expert analysis of my profile, how can we ensure that our assessment of me is accurate and most reflective of my natural strengths and ways of working?

>Summarize my final validated profile in one paragraph. I'll confirm whether it's accurate before we proceed.

6. **Apply your profile.** Start a new conversation. Paste in your final validated profile and use it as a lens for real decisions. Keeping this separate from your profile-building conversation prevents context dilution and keeps your profile clean.
>Here is my validated profile: [paste profile]. Using this as a foundation, evaluate [this scenario/job/opportunity/role/decision]. Where does it align with my natural strengths? Where would I be accommodating?

## Resources

### Tips
* Prompts are not necessarily meant to be executed in order or blindly. Prompts may change based upon how your conversation unfolds.
* Expect the profile-building process (steps 3-5) to take 15-20 exchanges. The depth comes from iteration, not from any single prompt.
* Keep your profile-building conversation (steps 3-5) separate from application (step 6). Start a new chat, paste in your final validated profile, and use it as a filter. This prevents context dilution over long conversations.
* If one of your assessments specifically measures something you care about (e.g., natural vs. adapted behavior), prompt Claude to use it as the anchor and layer the others on top.


### AI Tools
This experiment was conducted using [Claude](https://claude.ai) by Anthropic. The same approach should work with any AI assistant capable of processing uploaded documents and synthesizing across multiple sources. 
Claude details:
* $20/month plan
* Opus 4.6 Extended
* Extended thinking enabled

### Assessments
- **Behavioral Style Assessment (BSA):** Measures natural behavioral tendencies and workplace accommodations. Available through [Tom Perrin Consulting](https://www.tomperrinconsulting.com/).
- **CliftonStrengths (StrengthsFinder):** Identifies your top talent themes. Available at [gallup.com/cliftonstrengths](https://www.gallup.com/cliftonstrengths/).
- **Insights Discovery:** Personality profiling based on Jungian psychology. Available at [insights.com](https://www.insights.com/).

### Inspiration
- **Bill Richmond:** His article [A Life That Works Isn't the Same as a Life That Fits](https://billcrichmond.medium.com/a-life-that-works-isnt-the-same-as-a-life-that-fits-8e26e8a12010) posed three questions that started this experiment: What direction makes me more myself? What kinds of problems feel meaningful to engage? What contribution keeps showing up across contexts?
