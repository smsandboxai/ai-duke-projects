===============================================

8 nodes flow:

START
Input: product_discovery_report
1. Analyze requirements
   Validate input and extract structured product requirements.
   Output: clarified_requirements, project_scope, constraints
2. Prioritize features
   Rank features based on business value, user needs and other criteria.
   Output: prioritized_features
3. Assess feasibility
   Evaluate technical, business and operational feasibility.
   Output: feasibility_assessment
4. Create the roadmap
   Define delivery phases, milestones and dependencies.
   Output: roadmap
5. Generate the proposal
   Consolidate all planning outputs into one product proposal.
   Output: proposal
6. Review the proposal
   Evaluate quality, calculate score and generate feedback.
   Output: review_score, review_status, review_feedback
7. Revise the proposal
   Improve planning artifacts based on review feedback.
   Output: Updated planning artifacts, revision_count
8. Finalize the product plan
   Prepare the final deliverables and workflow outcome.
   Output: Final deliverables for review and final_status
END
Output: Approved plan or plan with revision-limit status

================================================

Edges (plus a conditional decision after the Review the Proposal node)

Normal execution - sequencial 

"""
Analyze requirements

Prioritize features

Assess feasibility

Create roadmap

Generate proposal

Review proposal

if ApprovedFinalize product plan then END
    else Needs revision
        Check revision limit   
        Revise proposal
        Return to Generate proposal
"""


There are actually three possible outcomes from the review:
Quality threshold achieved | Finalize product plan
Quality insufficient, revisions available | Revise proposal
Quality insufficient, revision limit reached | Finalize product plan with unsuccessful review status

===========================================================

Finalize the product plan specification

Final deliverables:
- Consolidate the latest planning artifacts.
- Save the final proposal and supporting documents.
- Record the final review score.
- Record whether the quality threshold was achieved.
- Record how many revisions were performed.
- Make the planning package available to the next development phase.

Finalize can have two different input conditions:
- Approved: the product plan is ready to proceed.
- Maximum revisions reached: the product plan is available, but its outstanding quality issues are documented.

============================================================

State design

discovery_report | Original input
clarified_requirements | Extracted requirements
project_scope | Project boundaries
constraints | Project limitations
prioritized_features | Ranked features
feasibility_assessment | Feasibility results
roadmap | Delivery plan
proposal | Consolidated proposal
review_status | Current quality gate status
review_score | Numerical quality score
review_feedback | Identified improvement areas
revision_count | Completed revisions
max_revisions | Configurable revision limit
final_status | Final workflow outcome

===============================================================
defining structural data inputs and outputs
===============================================================

Node 1 — Analyze Requirements

First nodePurpose: Transform the product discovery report into a structured product requirements specification.
This node also performs input validation.

Input: discovery_report.txt

Validation:
- Verify all expected sections exist.
- Check that there are user personas.
- Check that core features are present.
- Check that the business problem and product idea are described.
- Identify missing or contradictory information.


Output: clarified_requirements.json

{
  "product_overview": {
    "product_name": "",
    "description": "",
    "business_problem": "",
    "product_vision": "",
    "target_users": []
  },
  "user_requirements": [
    {
      "requirement_id": "UR-001",
      "persona": "",
      "user_pain_point": "",
      "user_need": "",
      "expected_outcome": ""
    }
  ],
  "functional_requirements": [
    {
      "requirement_id": "FR-001",
      "description": "",
      "source_feature": "",
      "priority": "unassigned"
    }
  ],
  "non_functional_requirements": [
    {
      "requirement_id": "NFR-001",
      "category": "",
      "description": "",
      "rationale": "",
      "status": "assumption"
    }
  ],
  "assumptions": [],
  "open_questions": []
}


Output 2: project_scope.json

{
  "objectives": [],
  "in_scope": [],
  "out_of_scope": [],
  "deliverables": [],
  "success_criteria": []
}

Output 3: constraints.json

{
  "technical": [],
  "business": [],
  "operational": [],
  "budget": [],
  "timeline": [],
  "dependencies": [],
  "risks": []
}

don't invent constraints.
If budget, technology or delivery deadlines aren't specified, mark them as unknown or assumptions

============================

Node 2 — Prioritize Features

Purpose: Take the features from product discovery and establish their relative importance.

Input
- clarified_requirements
- project_scope
- constraints

Output: prioritized_features.json

{
  "prioritization_method": "weighted_scoring",
  "criteria": {
    "user_value": 0.30,
    "business_value": 0.25,
    "urgency": 0.20,
    "implementation_effort": 0.15,
    "strategic_alignment": 0.10
  },
  "features": [
    {
      "feature_id": "F-001",
      "name": "",
      "description": "",
      "user_value": 5,
      "business_value": 4,
      "urgency": 5,
      "implementation_effort": 2,
      "strategic_alignment": 5,
      "weighted_score": 4.25,
      "rank": 1,
      "priority": "high",
      "rationale": "",
      "dependencies": []
    }
  ]
}

Use scoring scale 1–5.
Keep all features. Prioritization should establish implementation order, not silently remove features from the product.

===================================================================

Node 3 — Assess Feasibility

Purpose: Determine whether the proposed product and its features are realistically achievable across five dimensions:
1. Technical feasibility.
2. Business feasibility.
3. Operational feasibility.
4. Resource feasibility.
5. Timeline feasibility.

Input
- clarified_requirements
- project_scope
- constraints
- prioritized_features

Output: feasibility_assessment.json

{
  "overall_assessment": "conditionally_feasible",
  "overall_confidence": 0.85,
  "dimensions": [
    {
      "dimension": "technical",
      "status": "feasible",
      "score": 4,
      "rationale": "",
      "identified_issues": [],
      "recommendations": []
    }
  ],
  "feature_assessments": [
    {
      "feature_id": "F-001",
      "feasibility": "feasible",
      "complexity": "medium",
      "technical_dependencies": [],
      "resource_requirements": [],
      "risks": [],
      "recommendations": []
    }
  ],
  "critical_dependencies": [],
  "unresolved_risks": [],
  "recommendations": []
}

Overall assessment statuses:
- feasible
- conditionally_feasible
- not_feasible
- insufficient_information

Note: prioritization node determines feature value; the feasibility node determines its practicality.

==========================================================

Node 4 — Create the Roadmap

Purpose: Translate priorities and feasibility findings into a realistic delivery plan.

Input
- prioritized_features
- feasibility_assessment
- project_scope
- constraints

Output: roadmap.json

{
  "planning_horizon": "",
  "delivery_approach": "phased",
  "phases": [
    {
      "phase_id": "P-001",
      "name": "Foundation",
      "objective": "",
      "features": ["F-001"],
      "activities": [],
      "deliverables": [],
      "dependencies": [],
      "estimated_duration": "",
      "milestones": [
        {
          "name": "",
          "acceptance_criteria": []
        }
      ]
    }
  ],
  "critical_path": [],
  "key_dependencies": [],
  "delivery_risks": [],
  "timeline_assumptions": []
}

Instruction: 
- Dependencies and feasibility can change the implementation sequence.
- use relative periods such as:
    - Phase 1
    - Weeks 1–4
    - Month 2

Constrains: If there is insufficient information to estimate duration, explicitly label it as an estimate or unknown.

=============================================================

Node 5 — Generate the Proposal

Purpose: Consolidate all previous planning outputs into one coherent product development proposal.

Input:
- clarified_requirements
- project_scope
- constraints
- prioritized_features
- feasibility_assessment
- roadmap

Output: proposal.json

{
  "proposal_metadata": {
    "version": "1.0",
    "created_at": "",
    "status": "draft"
  },
  "executive_summary": "",
  "product_vision": "",
  "business_problem": "",
  "target_users": [],
  "proposed_solution": "",
  "product_requirements": {},
  "project_scope": {},
  "feature_strategy": {},
  "feasibility_summary": {},
  "delivery_roadmap": {},
  "constraints_and_risks": {},
  "success_metrics": [],
  "assumptions": [],
  "open_questions": []
}


The proposal should not introduce new product features, requirements or commitments that weren't established by the previous planning nodes.
It should reflect the decisions already made.

Output format: Structured proposal object, with a rendered Markdown version available for inspection.

======================================================================

Node 6 — Review the Proposal

Quality gateThis is one of the most important nodes in your entire workflow.
Its purpose is not to rewrite the proposal. It evaluates the quality and completeness of the planning package.

Input
- proposal
- clarified_requirements
- project_scope
- constraints
- prioritized_features
- feasibility_assessment
- roadmap
- revision_count
- max_revisions

Output: Three separate state objects

A. review_score.json

{
  "overall_score": 86,
  "threshold": 85,
  "dimension_scores": {
    "requirements_completeness": 90,
    "scope_clarity": 85,
    "feature_prioritization": 90,
    "feasibility": 80,
    "roadmap_quality": 85,
    "internal_consistency": 85
  }
}

B. review_status.json

{
  "status": "approved",
  "mandatory_checks_passed": true,
  "revision_required": false,
  "decision_reason": "The proposal meets the quality threshold."
}

Possible statuses:

- pending
- approved
- needs_revision
- max_revisions_reached

C. review_feedback.json

{
  "critical_issues": [],
  "major_issues": [],
  "minor_issues": [],
  "improvement_instructions": [
    {
      "issue_id": "REV-001",
      "affected_artifact": "roadmap",
      "affected_section": "phase_2",
      "problem": "",
      "recommended_action": "",
      "priority": "high"
    }
  ]
}

=============================================================

Node 7 — Revise the Proposal

Purpose: Improve the existing planning package based on review feedback. 
This node should not regenerate everything from scratch.

Input
- proposal
- All underlying planning artifacts.
- review_score
- review_status
- review_feedback
- revision_count
- max_revisions

Output

Updated planning artifacts, but only where necessary.

For example: revise.json

{
  "revision_summary": {
    "revision_number": 1,
    "changes_made": [
      {
        "artifact": "roadmap",
        "section": "phase_2",
        "change_description": ""
      }
    ],
    "unresolved_issues": []
  },
  "updated_artifacts": {
    "clarified_requirements": null,
    "project_scope": null,
    "constraints": null,
    "prioritized_features": null,
    "feasibility_assessment": null,
    "roadmap": {},
    "proposal": null
  }
}

The null values here mean no update was made to that artifact.

The node should increment revision_count by one.

The revision node capable of updating any planning artifact, not just the proposal.

After revision, the workflow returns to Generate the Proposal, which consolidates the latest artifacts.

==================================================================

Node 8 — Finalize the Product Plan

Purpose: Prepare the final deliverables and record the final workflow outcome.

Input
- All planning artifacts.
- Latest proposal.
- Latest review_score.
- Latest review_status.
- Latest review_feedback.
- revision_count.

Output: final_product_plan.json

{
  "final_status": "approved",
  "product_plan_version": "1.0",
  "deliverables": [
    {
      "name": "product_proposal.md",
      "format": "markdown",
      "status": "generated"
    },
    {
      "name": "product_roadmap.md",
      "format": "markdown",
      "status": "generated"
    },
    {
      "name": "feasibility_assessment.md",
      "format": "markdown",
      "status": "generated"
    }
  ],
  "final_review_score": 86,
  "revision_count": 1,
  "outstanding_issues": [],
  "next_phase_recommendation": "Proceed to product development"
}

The final node should not change the review decision. It should simply record and package it.

If the revision limit was reached, the final status should clearly indicate that the plan is incomplete or not approved.

===========================================

Complete node input/output matrix consolidated into one table.

Node | Input | Output
1. Analyze requirements | Discovery report | Requirements, scope, constraints
2. Prioritize features | Requirements, scope, constraints | Prioritized features
3. Assess feasibility | Requirements, scope, constraints, priorities | Feasibility assessment
4. Create roadmap | Priorities, feasibility, scope, constraints | Roadmap
5. Generate proposal | All planning artifacts | Proposal
6. Review proposal | Proposal, artifacts, revision metadata | Score, status, feedback
7. Revise proposal | Proposal, artifacts, review feedback | Updated artifacts, revision summary, revision count
8. Finalize product plan | Latest artifacts and review results | Final product plan and status

============================================================

Recommended LangGraph state organization

Use IDs to maintain traceability.

1. Use consistent IDs throughout the workflow:

- Requirements: FR-001, FR-002
- Features: F-001, F-002
- Risks: R-001, R-002
- Review issues: REV-001, REV-002
- Roadmap phases: P-001, P-002

This allows you to trace a feature from the original discovery report through prioritization, feasibility, roadmap and review.

2. Distinguish facts, assumptions and recommendations.

Every node should be able to distinguish:
- What was explicitly stated in the discovery report.
- What was inferred.
- What was assumed because information was missing.
- What the AI recommends.

This prevents workflow from turning assumptions into apparent business facts.

3. Keep the quality review independent from proposal generation.

The review node should assess the proposal against the original discovery report and the underlying planning artifacts, not simply trust the proposal's own claims.

This helps detect contradictions and unsupported statements.

========================================================

Start with Nodes 1–3:

1. Analyze requirements.
2. Prioritize features.
3. Assess feasibility.

Test whether the output of each node is structured, consistent and usable by the next node.

Once those three work reliably, the remaining nodes become much easier to implement.

The key architectural principle: Each node should have one clearly defined responsibility, a predictable input schema, and a predictable output schema. Your LangGraph state connects them, while your Markdown documents are the final presentation layer.