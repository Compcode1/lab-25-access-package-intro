Microsoft Entra Entitlement Management (Catalogs & Access Packages)
1. What an Access Package Is (Plain Language, Corrected)

An access package is not a bundle of files, sites, or tools that a user browses and selects from.

An access package is a governed rule that says:

“If a user is approved, Microsoft Entra will automatically assign that user to specific identity bindings (such as group membership or application roles), and will later remove them according to policy.”

That is its entire function.

It does not:

Present choices to the user

Expose a menu of resources

Grant permissions directly

It only assigns identity objects in a controlled way.

2. What a Catalog Actually Is (Why Your Mental Model Broke)

You remembered reading:

“A catalog is a collection of resources.”

That statement is technically true but semantically misleading.

A catalog is not:

A resource library

A self-service marketplace

Something end users ever see

A catalog is:

An internal allow-list for administrators that defines which assignable identity objects are allowed to be bundled into access packages.

Key correction:

Catalogs constrain designers

Not requesters

End users never interact with catalogs at all.

3. What We Actually Built (Concrete, No Abstraction)

In this lab, we built exactly one thing:

A governed workflow that, upon approval, adds a user to the METS Security Group.

That is not an analogy.
That is literally the outcome.

No files.
No SharePoint content.
No applications.

Just group membership, controlled by:

Request

Approval

(Optionally) expiration and review

4. Why This Felt Like “We Built Nothing”

Because group membership by itself does nothing unless:

Some other system is explicitly configured to trust that group.

That trust relationship was not pre-existing, so you never saw a payoff.

This caused the correct reaction:

“Why are we doing this at all?”

5. Why the SharePoint Detour Made It Worse

You attempted to visualize the effect by attaching the group to a SharePoint site. That was reasonable.

However:

The SharePoint site you created was Microsoft 365 group–connected

Microsoft 365 group–connected sites do not accept security groups

Therefore, the group you governed could not be consumed

This created a false conclusion:

“Access packages don’t work / are pointless”

In reality:

The governance layer worked

The authorization target was incompatible

6. Why This Does Not Match How Microsoft Describes It

Microsoft documentation uses the word “resource” to mean:

“Anything that can be automatically assigned to an identity”

Humans read “resource” as:

Site

App

Tool

Data

Microsoft means:

Group membership

App role assignment

Team membership

Site role binding

That semantic mismatch is the root cause of your confusion.

You were reasoning correctly.
The terminology was not.

7. Why Organizations Actually Use Access Packages

Organizations use access packages only when they have this problem:

“We need humans to approve who gets added to powerful groups, and we need that access to expire and be auditable.”

Typical real uses:

Joining a security team

Getting privileged app access

Temporary project membership

Partner access that must auto-expire

Access packages exist because manual group management does not scale or audit well.

8. Final Correct Mental Model (This Replaces the Old One)

Read this as the definitive replacement:

Access Packages govern how people are added to identity bindings; other systems grant access based on those bindings.

Nothing more.
Nothing less.

9. Why This Lab Is a “Failure Lab” (Correctly)

This lab failed not because:

You misunderstood basics

The product is broken

The steps were wrong

It failed because:

The conceptual payoff was invisible

The target system rejected the governed object

The documentation primed the wrong expectations

That makes this a valuable failure, not a wasted one.

10. What the Next Lab Must Do Differently (Preview Only)

A success lab must start with:

A resource that already trusts groups

And whose effect is immediately visible

Examples:

Enterprise application with group assignment

Azure role assignment

Microsoft 365 group as the governed object

But we do not proceed until this write-up fully lands.

Lab Write-Up
Microsoft Entra ID Governance — Entitlement Management
From Conceptual Failure to Functional Understanding
1. What Problem This Lab Was Actually Solving

The problem we were solving was not:

“How do users browse resources?”

“How do users pick permissions?”

“How do we give someone access to SharePoint?”

The problem Microsoft Entra ID Governance is designed to solve is this:

How do we control, approve, audit, and automatically reverse who is allowed to be added to powerful identity objects (especially groups)?

This lab explored that control plane, not downstream permissions.

2. The Core System Components (Explicitly Named)

Before explaining what we built, we must name the actors and objects precisely.

Identity System

Microsoft Entra ID (Identity Directory)
Stores users, groups, applications, and memberships.

Governance System

Microsoft Entra ID Governance → Entitlement Management
Governs how identities are assigned to other identity objects.

Identity Objects Involved

User: Lee Mazzilli

Group: METS Security Group (Microsoft Entra security group)

Nothing else is directly governed in this lab.

3. What a “Catalog” Was in This Lab (Explicit, No Abstraction)
What the Catalog Contained

The METS Security Catalog contained exactly one identity object:

The METS Security Group

That is the only object scoped by the catalog.

What “Scoped” Means (Critical)

By adding the METS Security Group to the catalog, we declared:

“This group is allowed to be governed by access packages created from this catalog.”

That is all a catalog does.

What the Catalog Did Not Do

The catalog did not:

Grant access

Contain files, sites, or tools

Appear to users

Allow users to select anything

The catalog was an administrator-only allow-list.

4. What the Access Package Was (Precisely)

The METS Security Group Access access package defined a single governed outcome:

“If approved, add the requester as a member of the METS Security Group.”

That is the enforcement action.

5. Exactly What the Access Package Controlled

The access package controlled four things, explicitly:

5.1 What Object Is Assigned

Target object: METS Security Group

Role: Member (not Owner)

This means approval results in group membership, nothing more.

5.2 Who Is Allowed to Request It

Eligibility was defined as:

All users in the tenant (including guests)

This means:

Any existing identity in Microsoft Entra ID could submit a request

No external tenants were involved.

5.3 Who Can Initiate the Request

Request initiation was defined as:

Self (the user themselves)

Admin (always implicitly allowed)

This means:

Lee Mazzilli could initiate his own request

5.4 How Approval Is Enforced

Approval was defined as:

Approval required

One approval stage

Specific approver: You (Global Administrator)

This means:

No automatic assignment

A human decision is mandatory

The decision is logged and auditable

6. What Governance Actually Means Here (No Vagueness)

“Governed” in this lab means:

A user cannot be added to the METS Security Group arbitrarily

Membership requires:

A formal request

An approval decision

A recorded audit trail

Membership can later be:

Expired

Reviewed

Automatically removed

This replaces:

Manual group edits

Email requests

Forgotten access

7. The End-to-End Flow That We Successfully Proved

This is the actual system behavior, step by step.

Step 1: New User Exists

Lee Mazzilli exists as a user in Microsoft Entra ID

Lee is not a member of the METS Security Group

Step 2: Lee Requests Access

Lee signs in to https://myaccess.microsoft.com

Lee sees the access package METS Security Group Access

Lee submits a request

Lee does not see:

Catalogs

Groups

Permissions

He only sees a requestable access package.

Step 3: Request Enters Governance Workflow

The request is evaluated against the Initial Policy

(The system-generated name for the access package policy)

Status becomes Pending Approval

Step 4: Human Approval Occurs

You sign in as the approver

You open My Access → Approvals

You approve Lee’s request

This is the governance decision point.

Step 5: Identity Mutation Happens Automatically

Upon approval, Microsoft Entra:

Adds Lee Mazzilli to the METS Security Group

Records:

Who approved

When

Under which policy

No admin manually touched the group.

8. Why This Is Not a Dynamic Group (Explicit Contrast)

This system is not equivalent to a dynamic group.

Dynamic group:

Attribute-based

Automatic

No approval

No expiration

No governance record

Access package:

Request-based

Human-approved

Time-bound (optional)

Auditable

Reversible

Same outcome (group membership), completely different control plane.

9. Why SharePoint Was a Red Herring in This Lab

SharePoint access was never the goal.

It was introduced only to:

Try to visualize an effect

Which failed because:

The SharePoint site type did not accept security groups

This did not invalidate the access package.

It only demonstrated an important rule:

Governance controls identity assignment; authorization systems must independently trust the governed object.

10. Final Correct Mental Model (Authoritative)

Replace all previous assumptions with this:

An access package is a governed workflow that controls how identities are assigned to other identity objects (most often groups), which downstream systems may use to grant access.

That statement is fully accurate, complete, and exam-safe.

11. Why Organizations Use This (Plain Business Reason)

Organizations use access packages because:

Group membership is powerful

Group sprawl is dangerous

Manual assignment does not scale

Auditors demand proof of approval

Access must be reversible

Access packages solve that problem — not resource browsing.

12. Lab Outcome (Correctly Stated)

This lab successfully demonstrated:

A catalog scoping which identity object (METS Security Group) may be governed

An access package defining:

Who may request (Lee)

Who must approve (you)

What identity change occurs (group membership)

A real, executed, approved request resulting in an automatic, auditable identity assignment

That is a complete, correct Entitlement Management implementation.