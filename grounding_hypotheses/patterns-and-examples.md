# Hypothesis Grounding: Patterns and Anti-Patterns

Illustrative examples showing strong vs. weak hypothesis grounding based on Sparrowe & Mayer (2011).

---

## Anti-Pattern 1: Argument by Citation

### ❌ Weak (citation-driven)

> Smith (2002) found that team diversity increases creativity. Jones and Lee (2008) showed that cognitive diversity enhances problem-solving. Brown (2015) demonstrated that informational diversity improves decision quality. Chen et al. (2019) established that functional diversity leads to more innovative outcomes. Based on these findings:
>
> **Hypothesis 1:** Team diversity is positively related to innovation performance.

**Problem:** The argument is a parade of citations with no explanatory logic. Why does diversity lead to innovation? The mechanism is invisible. The hypothesis doesn't flow from reasoning — it flows from a list.

### ✅ Strong (logic-driven with supporting citations)

> Teams composed of members with diverse knowledge bases and functional expertise are exposed to a wider range of perspectives when confronting problems. This broader cognitive repertoire means that diverse teams can draw on more categories of information when generating potential solutions, increasing the likelihood that novel combinations of ideas will emerge (Smith, 2002). Moreover, when team members hold different assumptions about how problems should be framed, they are more likely to challenge each other's taken-for-granted approaches, preventing premature convergence on familiar solutions (Jones & Lee, 2008). This constructive friction — uncomfortable but productive — forces deeper processing of alternatives and surfaces non-obvious connections between ideas. To the extent that innovation requires recombining existing knowledge in new ways, teams whose members collectively span a wider knowledge space should produce more innovative outcomes.
>
> **Hypothesis 1:** Team functional diversity is positively related to innovation performance.

**Why this works:** The logic is explicit (diverse knowledge → wider solution space → novel combinations → innovation). Citations support specific elements of the reasoning rather than replacing it.

---

## Anti-Pattern 2: Lack of Specificity

### ❌ Weak (theory invoked without bridging)

> Social exchange theory (Blau, 1964) suggests that when individuals receive benefits from others, they feel obligated to reciprocate. Therefore:
>
> **Hypothesis 2:** Supervisor developmental feedback is positively related to employee organizational citizenship behavior.

**Problem:** Social exchange theory tells us that favors beget reciprocation. But the leap from "reciprocity exists" to "developmental feedback → OCB" requires specific bridging logic. Why would feedback specifically trigger OCB (and not, say, task performance or loyalty)?

### ✅ Strong (specific bridging logic)

> When supervisors invest time in providing developmental feedback — going beyond routine evaluation to help employees identify growth opportunities and skill gaps — employees are likely to perceive this investment as a discretionary benefit that exceeds the supervisor's formal obligations. Because developmental feedback signals that the supervisor values the employee's long-term career trajectory, not merely their current task output, employees may interpret this investment as a form of personalized support that creates a felt obligation to reciprocate (Blau, 1964). Critically, the discretionary nature of the supervisor's investment is likely to be reciprocated in kind: employees respond not through mandated task performance (which is contractually obligated) but through voluntary contributions that similarly exceed their formal role requirements. Organizational citizenship behaviors — helping colleagues, volunteering for extra assignments, constructively voicing concerns — represent precisely this type of discretionary, beyond-role reciprocation.
>
> **Hypothesis 2:** Supervisor developmental feedback is positively related to employee organizational citizenship behavior.

**Why this works:** The argument bridges from the general principle (reciprocity) to the specific prediction (feedback → OCB) by explaining *why* developmental feedback specifically triggers *OCB* specifically. The causal chain is explicit: discretionary investment → felt obligation → discretionary reciprocation → OCB.

---

## Anti-Pattern 3: Fragmented Theorizing

### ❌ Weak (theory-per-hypothesis)

> Drawing on resource dependence theory, we argue that firms dependent on key suppliers will invest more in relationship-specific assets.
>
> **Hypothesis 1:** Supplier dependence → relationship-specific investments.
>
> Drawing on institutional theory, we argue that firms in highly regulated industries will adopt more formal governance mechanisms.
>
> **Hypothesis 2:** Regulatory pressure → formal governance.
>
> Drawing on social network theory, we argue that firms with more structural holes in their alliance networks will have better access to novel information.
>
> **Hypothesis 3:** Network structural holes → novel information access.

**Problem:** Three hypotheses, three unrelated theories. The model looks assembled after the fact. What holds these together?

### ✅ Strong (integrated narrative)

> We develop a model of how firms manage the tension between control and flexibility in inter-organizational relationships. This tension is multi-faceted: it arises from asymmetric dependence structures (resource dependence theory), from external institutional pressures for accountability (institutional theory), and from the information advantages embedded in network positions (social network theory). Rather than treating these as independent forces, we argue they interact to shape governance choices. Specifically, the degree of supplier dependence determines the *motivation* for governance investments, regulatory pressure shapes the *form* those investments take, and network position influences the *information environment* in which governance decisions are made. Together, these three forces create a configuration of conditions that jointly predict how firms balance relational and formal governance mechanisms.

**Why this works:** The three theories are joined by an overarching narrative (the control-flexibility tension) with a clear rationale for why all three are needed and how they connect.

---

## Anti-Pattern 4: Stating the Obvious

### ❌ Weak (trivially true)

> Job satisfaction reflects how positively employees feel about their work. Employees who feel positively about their work are less likely to want to leave their organization. Therefore:
>
> **Hypothesis 4:** Job satisfaction is negatively related to turnover intention.

**Problem:** A reviewer's reaction: "I can't imagine when the null could ever be the case." This is common knowledge, not a theoretical contribution.

### ✅ Strong (flirting with the null)

> While the conventional wisdom suggests that satisfied employees are unlikely to leave, there are compelling reasons to expect that this relationship may not hold uniformly. Employees with high job satisfaction may still leave if they perceive significantly better external opportunities, if their personal circumstances change, or if satisfaction is domain-specific (e.g., satisfied with colleagues but dissatisfied with growth prospects). Moreover, in labor markets characterized by high mobility norms — such as technology startups — voluntary turnover may be driven more by career scripts and identity aspirations than by current job affect. We propose, however, that in contexts where external opportunities are constrained and career scripts emphasize organizational tenure — such as our sample of mid-career professionals in established manufacturing firms — the satisfaction-retention link will be particularly strong because...

**Why this works:** By acknowledging why the null is plausible, the author makes the positive prediction more interesting and specifies the boundary conditions under which it should hold.

---

## Anti-Pattern 5: Disconnect Between Argument and Hypothesis

### ❌ Weak (the surprise hypothesis)

> [Two paragraphs discussing how organizational culture affects employee motivation, reviewing the organizational culture literature]
>
> **Hypothesis 5:** Transformational leadership moderates the relationship between organizational culture and innovation.

**Problem:** The argument was about culture and motivation. The hypothesis introduces leadership and innovation — neither of which was discussed. The reader is blindsided.

### ✅ Strong (natural arrival)

The text preceding the hypothesis should lead the reader to the point where:
1. The hypothesis is **not a surprise** — the argument clearly built toward this specific prediction
2. The reader **understands clearly why** the constructs are related

The hypothesis should feel like the natural conclusion of the argument, not a new idea introduced at the end.

---

## The "No-Citation" Writing Exercise

Sparrowe & Mayer (2011) recommend writing the theory section without citations first. Here's what that looks like:

### Step 1: Write the pure logic

> When employees receive negative performance feedback that attributes poor performance to factors within their control, they experience a threat to their sense of competence. This threat activates a self-regulatory response aimed at restoring the perceived competence gap. One way employees can restore competence perceptions is by seeking additional feedback from colleagues — not supervisors — because peer feedback carries lower evaluative threat while still providing diagnostic information. However, this feedback-seeking response depends on whether employees believe their abilities are malleable. Those who view competence as a fixed trait may interpret negative feedback as a permanent verdict, triggering withdrawal rather than active coping. Those who view competence as developable are more likely to see negative feedback as actionable information and respond by seeking learning opportunities.

### Step 2: Verify the logic
- Is the causal chain clear? ✅ (negative feedback → competence threat → self-regulation → peer feedback-seeking, moderated by implicit theory of ability)
- Is it persuasive without citations? ✅
- Does it lead to a specific prediction? ✅

### Step 3: Add citations to support, credit, and position
- Cite the competence threat literature
- Cite the self-regulation framework
- Cite the implicit theories of ability work
- Position relative to existing feedback-seeking research

---

## Process Narrative Example

When explaining HOW a relationship works, describe the intervening mechanisms:

> CEO narcissism → [inflated self-assessment of strategic judgment] → [resistance to disconfirming information from advisors] → [escalation of commitment to failing strategic initiatives] → [delayed strategic change] → reduced firm adaptability

Each link in the chain should be explained with its own logic. The mediators (in brackets) make the argument compelling because they explain the *process*, not just the correlation.

**Key guidance from Sparrowe & Mayer:** If you describe mediating mechanisms, operationalize and test them. Without empirical tests, reviewers will see the mediators as speculative.
