# AbroadCMS SaaS — Department Management, Multi-Department RBAC & Staff Sync, Strict Dashboard Isolation, and Student-Wise Target Tracking Architecture

> **Scope & Purpose:** Deep-dive architectural specification and implementation blueprint for introducing **Departments**, **Super-Admin-exclusive Department Creation & Field Controls**, **Multi-Department Counselor Assignments**, **Real-time Staff Permission/Access Synchronization**, **Strict Staff/Department Data Isolation (no company-wide totals leakage)**, and **Target Setting with Student-Wise Result Attribution** inside `abroad-cms-saas` (`crown-backend` + `crown-consultancy`).

---

## Table of Contents

1. [Executive Summary & Codebase Audit (Current Gaps)](#1-executive-summary--codebase-audit-current-gaps)
2. [Overall System Architecture & 3-Layer Isolation Flowchart](#2-overall-system-architecture--3-layer-isolation-flowchart)
3. [Feature 1: Department Model & Super-Admin-Only Creation](#3-feature-1-department-model--super-admin-only-creation)
   - [3.1 Department Use Cases in Abroad Consultancy](#31-department-use-cases-in-abroad-consultancy)
   - [3.2 Super Admin Exclusivity & Security Fix for Existing Role Quirks](#32-super-admin-exclusivity--security-fix-for-existing-role-quirks)
   - [3.3 Mongoose Schema Designs (`Department`, `CmsUser`, Domain Models)](#33-mongoose-schema-designs-department-cmsuser-domain-models)
   - [3.4 Entity-Relationship Diagram (ER Diagram)](#34-entity-relationship-diagram-er-diagram)
   - [3.5 UI Forms & Field-Level Visibility Rules](#35-ui-forms--field-level-visibility-rules)
   - [3.6 Department Creation & Assignment Workflow Flowchart](#36-department-creation--assignment-workflow-flowchart)
4. [Feature 2: Multi-Department Assignment & Staff Synchronization Engine](#4-feature-2-multi-department-assignment--staff-synchronization-engine)
   - [4.1 Multi-Department Counselor Design](#41-multi-department-counselor-design)
   - [4.2 Separating Module Permissions from Data Visibility Scope](#42-separating-module-permissions-from-data-visibility-scope)
   - [4.3 How Access, Roles & Data Sync Across Staff (4-Layer Sync)](#43-how-access-roles--data-sync-across-staff-4-layer-sync)
   - [4.4 Cross-Department Lead/Student Handoff Workflow](#44-cross-department-leadstudent-handoff-workflow)
   - [4.5 Real-Time Permission & Department Sync Sequence Diagram](#45-real-time-permission--department-sync-sequence-diagram)
5. [Feature 3: Strict Dashboard & Module Data Isolation ("Zero Company Totals Leakage")](#5-feature-3-strict-dashboard--module-data-isolation-zero-company-totals-leakage)
   - [5.1 Codebase Leak Matrix (Exact Files & Fixes Required)](#51-codebase-leak-matrix-exact-files--fixes-required)
   - [5.2 Unified 3-Layer Query Scope Engine (`buildDataScopeFilter`)](#52-unified-3-layer-query-scope-filter-builddatascopefilter)
   - [5.3 Dashboard KPI & Widget Isolation Specification](#53-dashboard-kpi--widget-isolation-specification)
   - [5.4 Data Isolation Decision Flowchart](#54-data-isolation-decision-flowchart)
6. [Feature 4: Target Setting & Student-Wise Result Tracking Engine](#6-feature-4-target-setting--student-wise-result-tracking-engine)
   - [6.1 Target Architecture & KPI Catalog](#61-target-architecture--kpi-catalog)
   - [6.2 Student-Wise Attribution & Anti-Double-Counting Rules](#62-student-wise-attribution--anti-double-counting-rules)
   - [6.3 Mongoose Schema Designs (`Target`, `ApplicationMilestone` Extensions)](#63-mongoose-schema-designs-target-applicationmilestone-extensions)
   - [6.4 Target Progress, Pace & Student-Wise Breakdown Algorithms](#64-target-progress-pace--student-wise-breakdown-algorithms)
   - [6.5 Target Setting & Student-Wise Verification Workflow Flowchart](#65-target-setting--student-wise-verification-workflow-flowchart)
   - [6.6 Student-Wise Result Attribution State & Pipeline Diagram](#66-student-wise-result-attribution-state--pipeline-diagram)
7. [GraphQL API, SaaS Contract & Socket Events Blueprint](#7-graphql-api-saas-contract--socket-events-blueprint)
8. [Phased Implementation Roadmap, Migration & Testing Checklist](#8-phased-implementation-roadmap-migration--testing-checklist)

---

## 1. Executive Summary & Codebase Audit (Current Gaps)

After auditing `crown-backend` and `crown-consultancy`, the platform already has strong foundations for **multi-tenant isolation** (`tenantScope` plugin) and **branch/sub-agent isolation** (`visibilityScope`), as well as granular module checkboxes (`ALL_PERMISSION_MODULES`) and student milestone logging (`ApplicationMilestone`, `DETAILED_STAGES_CONFIG`).

However, introducing **Departments**, **Multi-Department Counselors**, **Staff-Only Dashboard Visibility**, and **Student-Wise Targets** exposes **9 concrete gaps** in the current implementation:

| # | Current Codebase Location | What Exists Today | Why It Breaks the New Requirements |
|---|---|---|---|
| **1** | `crown-backend/src/services/visibilityScope.js` (L94-97) | `if (isOwner \|\| userType === "Consultancy" \|\| userType === "admin" \|\| userType === "super admin") return {};` | **Every Consultancy staff member** (including `role: "staff"` counselors) has `type === "Consultancy"`, so `visibilityScope(user)` returns `{}` — exposing **100% of company-wide data** across `getDashboard`, `getCommission`, `getIncom`, `getExpenses`, `getClasses`, and `getPaginatedStudents`. |
| **2** | `crown-backend/controller/consultancy/resolvers/queries/dashboard.queries.js` (L69-218) | `getDashboard` filters only by `visibilityScope(user)` and `createdAt`, plus `totalSubAgents` checks `user.type === "Consultancy"`. | A staff counselor logging into `/dashboard` sees **overall company totals**: company total leads, total abroad students, total tuition deposited, total tasks, total pending follow-ups, sub-agent count, and company lead sources. |
| **3** | `crown-backend/controller/consultancy/access/student.access.js` (L39-50, L105-126) | `getVisibleStudentFilter` includes `{ isEnroll: true }` unconditionally; `getAbroadStudentVisibilityFilter` only checks module access + Branch/SubAgent. | Even restricted `staff` can read **every enrolled abroad student** in the entire consultancy (`Abroad Application`, `Progress Tracker`, `GlobalSearch`), regardless of counselor assignment or department. |
| **4** | `crown-backend/controller/consultancy/access/permission.access.js` (L32-53) & `crown-consultancy/src/utils/permissions.ts` (L11-41) | `hasAllModuleAccess(user)` upgrades any user who has a non-`"None"` permission on all modules to `hasFullLeadAccess(user) === true`. | Module access ("can open page X") is conflated with **data visibility scope** ("can see everyone's records in page X"). Giving a senior counselor View access to all modules unintentionally grants company-wide data access. |
| **5** | `crown-backend/controller/consultancy/resolvers/mutations/organization.mutations.js` (L164) & `role.helper.js` (L42-43) | Creating a Branch creates a `CmsUser` with `type: "Branch"` and **`role: "Super Admin"`**. `isSuperAdminUser(user)` checks only `user.role === "super admin"`. | A Branch login passes `isSuperAdminUser(user)` checks! If Department creation uses only `isSuperAdminUser(user)`, Branch logins could gain Consultancy Super Admin privileges unless `type === "Consultancy"` / `isOwner` is enforced. |
| **6** | `crown-consultancy/src/app/dashboard/users/[type]/Form.tsx` (L382-514) & `user.mutations.js` | `UserForm` renders `ROLE_OPTIONS` including `"super admin"` to anyone with `Users` permission, and `createAndUpdateUser` does not block non-Super-Admins from creating/promoting Super Admins. | Any admin/staff with `Users` Edit access can create a Super Admin or alter protected fields. Department creation & department assignment fields must be strictly locked to Consultancy Super Admin. |
| **7** | `crown-backend/models/*` | Only `StockMovement.js` has `department: String`. Neither `Department` model nor `CmsUser.departmentIds` nor `Student.department` exists. | Impossible to group leads, abroad students, classes, tasks, or targets by department or assign a counselor to multiple departments. |
| **8** | `crown-backend/services/socket.js` (L147-181) & `lead-cache.service.js` (L85-99) | All Consultancy users join `studentProgressConsultancy`, `notificationGeneralConsultancy`, `activityConsultancy`. `buildLeadCacheKey` keys by `userScopeId` without department/scope version. | Realtime events (`student:changed`, `activity:created`, `notification:created`) broadcast company-wide to staff, and cached lead tab counts can go stale or collide when permissions/departments change. |
| **9** | `crown-backend/models/consultancy/ApplicationMilestone.js` & `company-report.service.js` | `ApplicationMilestone` tracks `{ student, user, action }` for only 4 actions (`visa_applied`, `visa_received`, `visa_rejected`, `documents_complete`); `UniversityStatus.offer` has no actor field; no `Target` model exists. | No way to set periodic targets per counselor/department or audit student-by-student which students achieved/missed target criteria without ambiguity on student reassignments. |

> **Important Test Suite Invariant:** `crown-backend/tests/visibility-scope-matrix.test.mjs` (L122-125) explicitly asserts that `visibilityScope(MAIN_OFFICE_STAFF)` returns `{}` because `visibilityScope` is the **2nd layer (Main Office vs Branch vs Sub-Agent)** isolation filter. Therefore, we MUST keep `visibilityScope` backward-compatible for org-unit isolation and introduce a dedicated **3rd layer (`departmentAndStaffScope`)** composed alongside it!

---

## 2. Overall System Architecture & 3-Layer Isolation Flowchart

To enforce strict multi-tenancy, branch/partner boundaries, and department/counselor isolation simultaneously, every GraphQL query, mutation, REST endpoint, export, report, and Socket.IO broadcast must pass through a **3-Layer Isolation Stack**:

1. **Layer 1 — Tenant Isolation (`tenantScope.js`)**: Automatically stamps & enforces `tenantId` at the Mongoose schema/middleware level. Fails closed if tenant context is missing.
2. **Layer 2 — Organization Unit Isolation (`visibilityScope.js`)**: Isolates `Consultancy` (Main Office) vs `Branch` (`{ branch }`) vs `Sub Agent` (`{ sub_agent }`).
3. **Layer 3 — Department & Personal Scope Isolation (`departmentScope.js` — NEW)**: Isolates Consultancy/Branch users by their assigned `departmentIds` and `dataScope` (`ALL_ORG` | `DEPARTMENT_ALL` | `OWN_ONLY`).

```mermaid
flowchart TD
    Req["Incoming Request (GraphQL / REST / Socket.IO)"] --> ResolveTenant["1. resolveTenant Middleware\n(Slug / Host -> Tenant)"]
    ResolveTenant --> Auth["2. authenticate / buildGraphQLContext\nVerify JWT + Active Session (sid) + Load Fresh CmsUser"]
    Auth --> SubGate["3. subscriptionGate & Entitlements\nCheck Plan Status + operationFeatureMap"]
    SubGate --> RoleCheck{"4. Module & Action RBAC\n(Has Module Permission?\nIs Super Admin for Protected Ops?)"}

    RoleCheck -- "Denied" --> Err403["Throw ForbiddenError (403)"]
    RoleCheck -- "Allowed" --> Layer1["Layer 1: Tenant Filter\n(tenantScope.js -> tenantId)"]

    Layer1 --> Layer2["Layer 2: Org-Unit Filter\n(visibilityScope.js -> Branch / SubAgent)"]
    Layer2 --> Layer3{"Layer 3: Department & Staff Scope\n(resolveEffectiveDataScope(user))"}

    Layer3 -- "Consultancy Super Admin\n(isOwner or Consultancy Super Admin)" --> FullOrg["Scope: Full Consultancy\n+ Optional UI Filters (Branch, Dept, Staff)"]
    Layer3 -- "Department Head\n(dataScope = DEPARTMENT_ALL)" --> DeptAll["Scope: Records where\ndepartment IN user.headDeptIds"]
    Layer3 -- "Counselor / Staff\n(dataScope = OWN_ONLY)" --> OwnStrict["Scope: Records where\ndepartment IN user.deptIds\nAND (team_member = user._id OR created_by = user._id)"]
    Layer3 -- "Multi-Dept Mixed Roles\n(e.g. Head in Dept A, Staff in Dept B)" --> UnionFilter["Scope: $or of\n(dept = DeptA) OR\n(dept = DeptB AND owner/assignee = user._id)"]

    FullOrg --> ExecDB["Execute MongoDB Query / Aggregation\n+ Scoped Cache Key"]
    DeptAll --> ExecDB
    OwnStrict --> ExecDB
    UnionFilter --> ExecDB

    ExecDB --> Realtime["Scoped Socket.IO Broadcast\n(user:userId + department:deptId + superAdmins)"]
```

---

## 3. Feature 1: Department Model & Super-Admin-Only Creation

### 3.1 Department Use Cases in Abroad Consultancy

In an abroad education consultancy SaaS, tenants organize departments in three common patterns (our schema supports all three uniformly via `category`):

| Department Category | Example Departments | Typical Assigned Staff | Primary Modules Used |
|---|---|---|---|
| `COUNSELING` / `DESTINATION` | Australia Desk, UK Desk, USA/Canada Desk, Europe/Japan Desk | Country Counselors, Senior Counselors | Leads, Followups Tracker, Abroad Application, Progress Tracker, Recommended Destination |
| `ADMISSIONS_VISA` | Documentation & Offer Processing, Visa & Compliance Dept | Application Officers, Visa Officers | Abroad Application, Progress Tracker, University Details, Checklists |
| `TEST_PREP` | IELTS / PTE / Duolingo / SAT Department | Instructors, Class Coordinators | Classes, Attendance, Leads (inquiryFor: `IELTS_CLASS`, `PTE_CLASS`) |
| `LEAD_INTAKE` | Front Desk / Telecalling / Digital Marketing | Receptionists, Telecallers | Leads, Events, Forms, Leads Tracker |
| `FINANCE_ADMIN` | Accounts & Commission Dept | Accountants | Generate Invoice, Commission, Income, Expenses |

A single **Consultancy** can create multiple Departments, optionally tied to a **Branch** (`branch: null` means Main Office / shared across consultancy, or `branch: ObjectId` scopes a department to a specific branch).

---

### 3.2 Super Admin Exclusivity & Security Fix for Existing Role Quirks

**Requirement:** Only the **Super Admin** can create/edit/delete/archive Departments, configure Department rules, or assign Staff to Departments & Data Scopes.

**Critical Existing Security Issue Found in Codebase:**
1. In `crown-backend/controller/consultancy/resolvers/mutations/organization.mutations.js` (L164), creating a Branch creates a `CmsUser` with `{ type: "Branch", role: "Super Admin" }`.
2. In `crown-backend/controller/consultancy/helpers/role.helper.js` (L42-43), `isSuperAdminUser(user)` returns `true` whenever `user.role` normalizes to `"super admin"`, **ignoring `user.type`**!
3. Therefore, a **Branch** login currently passes `isSuperAdminUser(user)`!

**Required Guard Helper (`crown-backend/controller/consultancy/helpers/role.helper.js` & `crown-consultancy/src/utils/permissions.ts`):**

```js
/**
 * True ONLY for the Consultancy-level Super Admin (workspace owner or promoted Consultancy Super Admin).
 * Branch and Sub-Agent logins NEVER qualify as Consultancy Super Admin, even if their legacy role string says "Super Admin".
 */
export const isConsultancySuperAdmin = (user) => {
  if (!user) return false;
  if (user.isOwner === true) return true;
  return (
    user.type === "Consultancy" &&
    getCanonicalUserRole(user.role) === "super admin"
  );
};
```

**Enforcement Rules for Department & Sensitive User Fields:**
1. **Department Mutations (`createOrUpdateDepartment`, `deleteDepartment`, `toggleDepartmentStatus`, `assignUsersToDepartment`)**:
   - MUST call `assertConsultancySuperAdmin(findUser)` at the very start of the resolver.
   - Regular `admin`, `staff`, `Branch`, and `Sub Agent` users receive `ForbiddenError("Only Consultancy Super Admin can manage departments.")`.
2. **User Mutations (`createAndUpdateUser`, `updateUserDepartments`)**:
   - Only `isConsultancySuperAdmin(actor)` can:
     - Set `role = "super admin"` (fixes existing privilege escalation!).
     - Modify `departmentAssignments`, `primaryDepartment`, `globalDataScope`, or `canViewCompanyTotals`.
     - Edit another Super Admin or Owner account.
   - If a non-Super-Admin (`admin` or `staff` with `Users` permission) calls `createAndUpdateUser`, the backend **strips/ignores** `departmentAssignments`, `globalDataScope`, and rejects `role === "super admin"`, or restricts `Users` management to Super Admin altogether if desired.
3. **Frontend Sidebar & Route Guard**:
   - Add `"Departments"` and `"Targets"` to `ALL_PERMISSION_MODULES` (`permissions.constants.js` + `rolePermissions.ts`).
   - `/dashboard/departments` route and Sidebar link require `isConsultancySuperAdmin(user)` (never shown to regular `staff` or `Branch`/`Sub Agent`).

---

### 3.3 Mongoose Schema Designs (`Department`, `CmsUser`, Domain Models)

#### A. New Model: `crown-backend/models/consultancy/Department.js`

Must use `tenantScope` plugin and be registered in `TENANT_MODELS` (`crown-backend/src/models/tenantModelRegistry.js`) and `crown-backend/src/models/loadAllModels.js`.

```js
import pkg from "mongoose";
import { tenantScope } from "../../src/plugins/tenantScope.js";

const { Schema, model, models } = pkg;

const DepartmentPermissionTemplateSchema = new Schema(
  {
    module: { type: String, required: true },
    permission: {
      type: [String],
      enum: ["View", "Edit", "Delete", "None"],
      default: ["None"],
    },
  },
  { _id: false }
);

const DepartmentSchema = new Schema(
  {
    consultancy: {
      type: Schema.Types.ObjectId,
      ref: "Consultancy",
      required: true,
      index: true,
    },
    branch: {
      type: Schema.Types.ObjectId,
      ref: "Branch",
      default: null, // null = Consultancy-wide / Main Office department
      index: true,
    },
    name: {
      type: String,
      required: true,
      trim: true,
      maxlength: 100,
    },
    code: {
      type: String,
      required: true,
      trim: true,
      uppercase: true,
      maxlength: 20, // e.g., "AUS-DESK", "IELTS", "VISA-OPS"
    },
    category: {
      type: String,
      enum: [
        "COUNSELING",
        "ADMISSIONS_VISA",
        "TEST_PREP",
        "LEAD_INTAKE",
        "FINANCE",
        "MARKETING",
        "OPERATIONS",
        "CUSTOM",
      ],
      default: "COUNSELING",
    },
    description: { type: String, default: "", maxlength: 500 },
    color: { type: String, default: "#0F766E" }, // Badge / chart color
    icon: { type: String, default: "Building2" },

    // Department leadership (optional; still bound to department scope, never full company)
    head: {
      type: Schema.Types.ObjectId,
      ref: "CmsUser",
      default: null,
    },

    // Default modules & permissions suggested when assigning a staff user to this department
    defaultModulePermissions: {
      type: [DepartmentPermissionTemplateSchema],
      default: [],
    },

    // Modules enabled specifically for records in this department
    allowedModules: {
      type: [String],
      default: [
        "Dashboard",
        "Leads",
        "Leads Tracker",
        "Abroad Application",
        "Progress Tracker",
        "Tasks",
        "University Details",
        "Checklists",
      ],
    },

    // Controls default data visibility for members of this department
    defaultMemberDataScope: {
      type: String,
      enum: ["OWN_ONLY", "DEPARTMENT_ALL"],
      default: "OWN_ONLY", // Secure by default: staff see only their own records
    },

    // Auto-routing metadata (e.g., auto-tag leads matching specific countries or inquiryFor)
    routingCountries: { type: [String], default: [] },
    routingInquiryFor: { type: [String], default: [] }, // e.g., ["IELTS_CLASS", "PTE_CLASS"]

    // Default KPI target template when creating targets for this department
    defaultMonthlyTargets: {
      leadsConverted: { type: Number, default: 0, min: 0 },
      applicationsSubmitted: { type: Number, default: 0, min: 0 },
      offersReceived: { type: Number, default: 0, min: 0 },
      visaApplied: { type: Number, default: 0, min: 0 },
      visaGranted: { type: Number, default: 0, min: 0 },
    },

    isDefault: { type: Boolean, default: false }, // Fallback department for legacy/public web leads
    isActive: { type: Boolean, default: true, index: true },

    createdBy: { type: Schema.Types.ObjectId, ref: "CmsUser", required: true },
    updatedBy: { type: Schema.Types.ObjectId, ref: "CmsUser", default: null },
  },
  { timestamps: true }
);

DepartmentSchema.index({ tenantId: 1, code: 1 }, { unique: true });
DepartmentSchema.index({ tenantId: 1, branch: 1, name: 1 }, { unique: true });
DepartmentSchema.index({ tenantId: 1, isActive: 1 });

DepartmentSchema.plugin(tenantScope);

export const Department =
  models.Department || model("Department", DepartmentSchema);
```

---

#### B. Updates to `crown-backend/models/admin/CmsUser.js`

Extend `CmsUserSchema` without breaking existing `id`, `type`, `role`, `permissions`, `isOwner`:

```js
const DepartmentAssignmentSchema = new Schema(
  {
    department: {
      type: Schema.Types.ObjectId,
      ref: "Department",
      required: true,
    },
    roleInDepartment: {
      type: String,
      enum: ["HEAD", "SUPERVISOR", "COUNSELOR", "STAFF"],
      default: "COUNSELOR",
    },
    // Per-department record visibility:
    // OWN_ONLY       -> Only students/leads/tasks assigned to or created by this user in this dept
    // DEPARTMENT_ALL -> All records inside THIS department (only valid if assigned by Super Admin)
    dataScope: {
      type: String,
      enum: ["OWN_ONLY", "DEPARTMENT_ALL"],
      default: "OWN_ONLY",
    },
    isPrimary: {
      type: Boolean,
      default: false,
    },
    assignedBy: {
      type: Schema.Types.ObjectId,
      ref: "CmsUser",
      default: null,
    },
    assignedAt: {
      type: Date,
      default: Date.now,
    },
  },
  { _id: false }
);

// New fields added to CmsUserSchema:
// 1. Rich per-department assignments (many-to-many)
departmentAssignments: {
  type: [DepartmentAssignmentSchema],
  default: [],
},

// 2. Denormalized ObjectId array for fast indexed MongoDB $in queries & cache keys
departmentIds: {
  type: [{ type: Schema.Types.ObjectId, ref: "Department" }],
  default: [],
  index: true,
},

// 3. Default department pre-selected when this counselor creates a Lead / Student / Task
primaryDepartment: {
  type: Schema.Types.ObjectId,
  ref: "Department",
  default: null,
},

// 4. Master visibility ceiling (Super Admin only can set ALL_ORG)
globalDataScope: {
  type: String,
  enum: ["OWN_ONLY", "DEPARTMENT_SCOPED", "ALL_ORG"],
  default: "OWN_ONLY",
},

// 5. Monotonic counter incremented whenever role, permissions, or departmentAssignments change.
// Used for cache invalidation & forcing instant frontend + socket room resync.
accessVersion: {
  type: Number,
  default: 1,
},
```

> **Invariant enforced in `CmsUserSchema.pre("save")` & mutation service:**
> - Automatically synchronize `departmentIds = [...new Set(departmentAssignments.map(a => a.department))]`.
> - Ensure at most one `isPrimary: true` entry exists, and sync `primaryDepartment` to it (or first entry if none marked).
> - If `isOwner === true` or (`type === "Consultancy"` and `role === "super admin"`), `globalDataScope` defaults to `"ALL_ORG"`; for `role === "staff"`, `globalDataScope` is clamped to `"OWN_ONLY"` or `"DEPARTMENT_SCOPED"` (never `"ALL_ORG"`).

---

#### C. Domain Model Additions (`department` Field Across Operational Collections)

Add `department` (and optional cross-department handoff fields on `Student`) to every tenant operational collection:

| Model (`crown-backend/models/consultancy/...`) | New Fields | Indexes to Add |
|---|---|---|
| `Student.js` | `department: { type: Schema.Types.ObjectId, ref: "Department", default: null }` <br> `sharedDepartments: [{ type: Schema.Types.ObjectId, ref: "Department" }]` <br> `departmentHistory: [{ fromDepartment, toDepartment, transferredBy, transferredAt, reason }]` | `{ tenantId: 1, department: 1, isEnroll: 1, createdAt: -1 }` <br> `{ tenantId: 1, department: 1, team_member: 1, isEnroll: 1, createdAt: -1 }` <br> `{ tenantId: 1, sharedDepartments: 1 }` |
| `Task.js` | `department: { type: Schema.Types.ObjectId, ref: "Department", default: null }` | `{ tenantId: 1, department: 1, assignTo: 1, status: 1 }` |
| `Remark.js` | `department: { type: Schema.Types.ObjectId, ref: "Department", default: null }` | `{ tenantId: 1, department: 1, team_member: 1, createdAt: -1 }` |
| `Class.js` & `StudentClass.js` | `department: { type: Schema.Types.ObjectId, ref: "Department", default: null }` | `{ tenantId: 1, department: 1, createdAt: -1 }` |
| `StudentStatus.js` & `UniversityStatus.js` | `department: { type: Schema.Types.ObjectId, ref: "Department", default: null }` | `{ tenantId: 1, department: 1, student: 1 }` |
| `Document.js` | `department: { type: Schema.Types.ObjectId, ref: "Department", default: null }` | `{ tenantId: 1, department: 1, student: 1 }` |
| `Incom.js`, `Expenses.js`, `Commission.js`, `Invoice.js`, `DraftInvoice.js` | `department: { type: Schema.Types.ObjectId, ref: "Department", default: null }` <br> `created_by: { type: Schema.Types.ObjectId, ref: "CmsUser", default: null }` <br> `student: ...` (link on `Incom` if student fee) | `{ tenantId: 1, department: 1, createdAt: -1 }` |
| `ApplicationMilestone.js` | `department: { type: Schema.Types.ObjectId, ref: "Department", default: null }` <br> `creditedUser: { type: Schema.Types.ObjectId, ref: "CmsUser", default: null }` <br> `metadata: { type: Schema.Types.Mixed, default: {} }` | `{ tenantId: 1, department: 1, action: 1, createdAt: -1 }` <br> `{ tenantId: 1, creditedUser: 1, action: 1, createdAt: -1 }` |
| `Activity.js` & `Notification.js` | `department: { type: Schema.Types.ObjectId, ref: "Department", default: null }` <br> `readByUsers: [{ type: Schema.Types.ObjectId, ref: "CmsUser" }]` (on `Notification` for accurate per-staff unread count!) | `{ tenantId: 1, department: 1, createdAt: -1 }` |

---

### 3.4 Entity-Relationship Diagram (ER Diagram)

```mermaid
erDiagram
    TENANT ||--o{ DEPARTMENT : "owns (tenantId)"
    TENANT ||--o{ CMS_USER : "employs (tenantId)"
    BRANCH ||--o{ DEPARTMENT : "optional scope (branch)"
    DEPARTMENT ||--o{ DEPARTMENT_ASSIGNMENT : "assigned to"
    CMS_USER ||--o{ DEPARTMENT_ASSIGNMENT : "belongs to (1..N)"
    DEPARTMENT ||--o{ STUDENT : "owns (department)"
    CMS_USER ||--o{ STUDENT : "handles (team_member / created_by)"
    STUDENT ||--o{ APPLICATION_MILESTONE : "achieves"
    DEPARTMENT ||--o{ APPLICATION_MILESTONE : "credited dept"
    CMS_USER ||--o{ APPLICATION_MILESTONE : "credited staff"
    DEPARTMENT ||--o{ TARGET : "has targets"
    CMS_USER ||--o{ TARGET : "has personal targets"
    TARGET ||--o{ APPLICATION_MILESTONE : "verified via student milestones"
    STUDENT ||--o| STUDENT_STATUS : "has stages"
    STUDENT ||--o| UNIVERSITY_STATUS : "has offer/visa/enroll"

    DEPARTMENT {
        ObjectId _id PK
        ObjectId tenantId FK
        ObjectId branch FK
        string name
        string code
        string category
        ObjectId head FK
        string defaultMemberDataScope
        array defaultModulePermissions
        boolean isActive
    }

    CMS_USER {
        ObjectId _id PK
        ObjectId tenantId FK
        string type
        string role
        boolean isOwner
        array departmentIds
        ObjectId primaryDepartment FK
        string globalDataScope
        number accessVersion
        array permissions
    }

    DEPARTMENT_ASSIGNMENT {
        ObjectId department FK
        string roleInDepartment
        string dataScope
        boolean isPrimary
        ObjectId assignedBy FK
        date assignedAt
    }

    STUDENT {
        ObjectId _id PK
        ObjectId tenantId FK
        ObjectId branch FK
        ObjectId department FK
        array sharedDepartments
        ObjectId team_member FK
        ObjectId created_by FK
        ObjectId convertedBy FK
        boolean isEnroll
        string status
    }

    TARGET {
        ObjectId _id PK
        ObjectId tenantId FK
        ObjectId department FK
        string assigneeType
        ObjectId assigneeUser FK
        string periodType
        date startDate
        date endDate
        array metrics
        string attributionPolicy
    }

    APPLICATION_MILESTONE {
        ObjectId _id PK
        ObjectId tenantId FK
        ObjectId student FK
        ObjectId department FK
        ObjectId user FK
        ObjectId creditedUser FK
        string action
        date createdAt
    }
```

---

### 3.5 UI Forms & Field-Level Visibility Rules

#### A. Department Management Page (`/dashboard/departments` — Super Admin ONLY)

Fields on `DepartmentForm.tsx` (visible & editable **only** when `isConsultancySuperAdmin(user)` is `true`):

| Section | Field Name | Input Type | Validation & Behavior |
|---|---|---|---|
| **Basic Info** | `name` | Text Input | Required, 2–100 chars (e.g. `"Australia Counseling"`) |
| | `code` | Text Input (auto-slug uppercase) | Required, unique per tenant (e.g. `"AUS-CNSL"`) |
| | `category` | Select | `COUNSELING`, `ADMISSIONS_VISA`, `TEST_PREP`, `LEAD_INTAKE`, `FINANCE`, `MARKETING`, `OPERATIONS`, `CUSTOM` |
| | `branch` | Branch Select (`"Main Office / All"` or specific Branch) | Optional; restricts department visibility to that branch if set |
| | `color` & `icon` | Color Swatch + Icon Picker | Used in badges, charts, and switcher pills |
| | `isDefault` | Switch | Marks fallback department for web/QR leads with no explicit department |
| | `isActive` | Switch | Soft-deactivates department without deleting historical student data |
| **Leadership & Security** | `head` | User Select (Active Staff/Admin) | Optional Department Lead |
| | `defaultMemberDataScope` | Radio (`OWN_ONLY` / `DEPARTMENT_ALL`) | Default `"OWN_ONLY"` ("Staff see only their own students & leads") |
| **Access Template** | `defaultModulePermissions` | Module Matrix (`View` / `Edit` / `Delete` / `None`) | Optional quick-apply permission template when assigning staff to this dept |
| **Auto-Routing** | `routingCountries` | Multi-Select Country Tags | Auto-assigns incoming leads with matching `intrested_country` |
| | `routingInquiryFor` | Multi-Select (`COUNSELING`, `IELTS_CLASS`, `PTE_CLASS`, `DUOLINGO_CLASS`) | Auto-routes class/counseling inquiries to this department |
| **Target Defaults** | `defaultMonthlyTargets` | Numeric Inputs (`leadsConverted`, `applicationsSubmitted`, `offersReceived`, `visaApplied`, `visaGranted`) | Pre-populates monthly/intake target creation forms |

#### B. User Form Updates (`crown-consultancy/src/app/dashboard/users/[type]/Form.tsx`)

How fields behave depending on **who is viewing/editing** the form:

| Field / Tab | Consultancy Super Admin | Non-Super Admin (`admin` / `staff` with `Users` permission) |
|---|---|---|
| **Profile** (`fname`, `lname`, `email`, `number`, `image`) | Editable | Editable (except cannot edit Super Admin / Owner) |
| **Role** (`super admin` / `admin` / `staff`) | All 3 options selectable | `"super admin"` option **disabled/hidden**; cannot escalate above own role |
| **Global Data Scope** (`OWN_ONLY` / `DEPARTMENT_SCOPED` / `ALL_ORG`) | Editable (shows warning when `ALL_ORG` selected) | **Hidden** (or read-only badge); defaults to `OWN_ONLY` |
| **Departments (Multi-Select Matrix)** | Editable: Add 1..N departments, set `roleInDepartment` (`COUNSELOR` / `HEAD` / `SUPERVISOR`), set per-dept `dataScope` (`OWN_ONLY` / `DEPARTMENT_ALL`), pick `Primary Department`, click **"Apply Dept Default Permissions"** | **Read-only view** (or hidden completely if editing own profile), cannot add/remove departments |
| **Access Settings (Module Checkboxes)** | All modules including `Departments`, `Targets`, `Access Setting` | Cannot grant `Departments`, `Targets` (Admin manage), or `Access Setting` unless Super Admin |

#### C. Lead / Student / Task Creation Form Fields

- **`department` Field**:
  - **Super Admin**: Dropdown of **all active departments** in the consultancy (defaults to selected filter or default dept).
  - **Multi-Department Counselor**: Dropdown showing **only their assigned `user.departments`**, pre-selected to `user.primaryDepartment`.
  - **Single-Department Counselor**: Read-only badge (or hidden auto-stamped field) showing their single assigned department — **cannot submit a record into another department**.
- **`team_member` (Assigned Counselor) Field**:
  - **Super Admin / Dept Head (`DEPARTMENT_ALL`)**: Dropdown of staff belonging to the selected `department` (syncing staff list dynamically when `department` changes!).
  - **Regular Staff (`OWN_ONLY`)**: Locked to `self` (`user._id`), matching existing `applyLeadTeamMemberAssignment` security rules.

---

### 3.6 Department Creation & Assignment Workflow Flowchart

```mermaid
flowchart TD
    Start(["Super Admin opens /dashboard/departments"]) --> VerifySA{"Backend & UI Check:\nisConsultancySuperAdmin(user)?"}
    VerifySA -- "No (Staff / Admin / Branch / SubAgent)" --> Deny["Hide Menu + Return 403 ForbiddenError"]
    VerifySA -- "Yes" --> CreateDept["Super Admin fills Department Form:\nName, Code, Category, Branch, Head,\ndefaultMemberDataScope = OWN_ONLY,\nModule Templates, Target Defaults"]

    CreateDept --> SaveDept["Mutation: createOrUpdateDepartment\nValidate unique code + tenantScope"]
    SaveDept --> EmitAudit["Write Activity Log +\nInvalidate Department Cache"]

    EmitAudit --> AssignStaff["Super Admin opens User Form (/dashboard/users/[id])\nor Department Members Modal"]
    AssignStaff --> MultiSelect["Assign Counselor to Multiple Departments:\ne.g. Dept A (Australia Desk - COUNSELOR - OWN_ONLY - Primary)\n+ Dept B (IELTS Prep - COUNSELOR - OWN_ONLY)"]

    MultiSelect --> SaveUser["Mutation: createAndUpdateUser / assignUserDepartments\n1. Update CmsUser.departmentAssignments & departmentIds\n2. Increment CmsUser.accessVersion (+1)\n3. Optionally merge Department defaultModulePermissions"]

    SaveUser --> SyncNotify["Trigger 4-Layer Sync:\n- Invalidate leadCacheInstance\n- Emit socket 'staff:access-updated' to user:staffId\n- Re-join socket rooms for new departmentIds"]
    SyncNotify --> Done(["Staff UI & Dashboard Immediately Reflect Assigned Departments"])
```

---

## 4. Feature 2: Multi-Department Assignment & Staff Synchronization Engine

### 4.1 Multi-Department Counselor Design

A single counselor (`CmsUser`) can be assigned to **multiple departments** simultaneously (e.g., Counselor Ram handles both **Australia Counseling** and **IELTS Classes**, or acts as **Counselor** in UK Desk and **Head** in Canada Desk).

#### How Multi-Department Assignment Works in Queries & UI:

1. **Union Visibility Across Assigned Departments:**
   - Ram's accessible department set is $D_{\text{user}} = \{ d_1, d_2, \dots, d_k \}$.
   - In **Department-Switcher UI** (placed cleanly in the Dashboard & Table headers):
     - If `user.departments.length > 1`, show a switcher pill:
       - `All My Departments (2)` *(default — shows union of Ram's records in Dept A + Dept B)*
       - `Australia Desk` *(filters to only Dept A)*
       - `IELTS Prep` *(filters to only Dept B)*
     - If `user.departments.length === 1`, show a clean static badge (`Australia Desk`).
     - If `user.departments.length === 0` (and not Super Admin), fail closed: show an empty state `"No department assigned yet. Contact your Super Admin."` (never fall back to company totals!).
2. **Per-Department Granular Scope (`dataScope` inside each `DepartmentAssignment`):**
   - Suppose Counselor Sita has:
     - `Australia Desk`: `roleInDepartment = "HEAD"`, `dataScope = "DEPARTMENT_ALL"`
     - `UK Desk`: `roleInDepartment = "COUNSELOR"`, `dataScope = "OWN_ONLY"`
   - Our backend scope builder generates an exact MongoDB `$or` across both rules:
     ```js
     {
       $or: [
         // In Australia Desk, Sita sees all Australia Desk records
         { department: AUS_DEPT_ID },
         // In UK Desk, Sita sees ONLY her own assigned/created records
         {
           department: UK_DEPT_ID,
           $or: [{ team_member: sita._id }, { created_by: sita._id }],
         },
       ],
     }
     ```
   - Notice Sita **still never sees** USA Desk, Finance Dept, or overall company totals!

---

### 4.2 Separating Module Permissions from Data Visibility Scope

A critical architectural upgrade in this codebase is separating **two orthogonal axes**:

1. **Axis A — Functional / Module Permission ("Which pages & buttons can the user access?")**:
   - Controlled by `CmsUser.permissions` (`Dashboard`, `Leads`, `Abroad Application`, `Progress Tracker`, `Tasks`, `Classes`, `Income`, `Expenses`, `Commission`, `Departments`, `Targets`, etc. with `View`, `Edit`, `Delete`, `None`).
2. **Axis B — Data Scope ("Which rows & metrics inside those pages can the user see?")**:
   - Controlled by `isConsultancySuperAdmin(user)` + `globalDataScope` + `departmentAssignments`.

**Crucial Fix Required in Existing Code:**
In `crown-backend/controller/consultancy/access/permission.access.js` (L52-53) and `crown-consultancy/src/utils/permissions.ts` (L35-41):
```js
// CURRENT (BUGGY FOR DEPARTMENT ISOLATION):
export const hasFullLeadAccess = (user) =>
  isSuperAdminUser(user) || isAdminUser(user) || hasAllModuleAccess(user);
```
Because `hasAllModuleAccess(user)` checked if a user had non-`"None"` on every module, giving a counselor `"View"` on all modules accidentally granted `hasFullLeadAccess` (company-wide data!).

**New Design:**
- Rename/replace `hasFullLeadAccess(user)` with two distinct functions:
  1. `hasCompanyWideDataAccess(user)`:
     - Returns `true` **ONLY** when `isConsultancySuperAdmin(user) || (isAdminUser(user) && user.globalDataScope === "ALL_ORG")`.
     - **NEVER** returns `true` just because checkboxes were ticked in `permissions[]`!
  2. `canAccessModule(user, module, action = "View")`:
     - Checks `user.permissions` (plus Super Admin bypass).

---

### 4.3 How Access, Roles & Data Sync Across Staff (4-Layer Sync)

When the Super Admin edits a staff member's Role, Module Permissions, or Assigned Departments — OR when staff members collaborate on leads/students/tasks — everything stays synchronized across 4 layers:

#### Layer 1: Database & Request Context Sync (Zero Stale JWT Claims)
- The JWT in `crown-backend/src/auth/jwt.js` intentionally holds only `{ sub, tid, role, sid }`.
- Every GraphQL call (`crown-backend/src/graphql/context.js` L96) and REST call (`crown-backend/src/middleware/authenticate.js` L69) **re-fetches `CmsUser` live from MongoDB** by `payload.sub`.
- Therefore, the moment Super Admin saves changes to `CmsUser.permissions`, `CmsUser.role`, or `CmsUser.departmentAssignments`, **the very next API call made by that staff member immediately enforces the new department/permission restrictions** — even if their browser hasn't refreshed yet!

#### Layer 2: `GET /tenant-meta/summary` + `GET_ADMIN` Sync
- Extend `handleGetSummary` in `crown-backend/src/routes/tenantMeta.js` (L324-331) and GraphQL `user` type in `auth-user.typedefs.js` to return:
  - `departmentIds`, `primaryDepartment`, `globalDataScope`, `accessVersion`, and populated `departments` summary (`_id`, `name`, `code`, `color`, `roleInDepartment`, `dataScope`, `isPrimary`).
- Extend `TenantMetaSummary` in `saas-docs/contract/saas-contract.ts` and run `node saas-docs/scripts/sync-contract.mjs` so `crown-backend`, `crown-consultancy`, `crown-admin`, and `crown-marketing` stay 100% contract-verified (`verify-contract-integrity.mjs`).

#### Layer 3: In-Memory Cache & Apollo/React Query Sync
- In `crown-backend/controller/consultancy/services/lead-cache.service.js`:
  - Update `buildLeadCacheKey` to include `user._id`, `user.accessVersion`, `deptIdsHash`, `globalDataScope`, and `selectedDepartmentId`:
    ```js
    // Old: `${consultancyId}:${userScopeId}:${filterHash}`
    // New: `${consultancyId}:${user._id}:v${user.accessVersion || 1}:${scopeHash}:${selectedDeptId || "all"}:${filterHash}`
    ```
  - Whenever `createAndUpdateUser`, `createOrUpdateDepartment`, or `assignUserDepartments` runs, call `invalidateLeadCache(consultancyId)`.
- On the frontend (`crown-consultancy`):
  - When a sync event arrives, clear/invalidate both **Apollo Client** (`apolloClient.refetchQueries({ include: "active" })`) and **TanStack Query** (`queryClient.invalidateQueries()`), because `crown-consultancy` uses **both** Apollo (`dashboard/page.tsx`, `users`, `reports`) and TanStack Query (`AbroadStudentClient.tsx`, `leads`)!

#### Layer 4: Socket.IO Room Partitioning & Live Staff Sync (`services/socket.js` & `services/realtime.js`)
Currently in `crown-backend/services/socket.js` (L147-181), **all Consultancy users join the entire consultancy's broadcast rooms**:
- `studentProgressConsultancy(consultancyId)`
- `notificationGeneralConsultancy(consultancyId)`
- `activityConsultancy(consultancyId)`

**New Department-Aware Socket Room Topology:**

```js
// Add to realtimeRooms in crown-backend/services/socket.js:
departmentRecords: (deptId) => `department:${idOf(deptId)}:records`,
departmentNotifications: (deptId) => `department:${idOf(deptId)}:notifications`,
departmentHeads: (deptId) => `department:${idOf(deptId)}:heads`,
superAdminConsultancy: (consultancyId) => `consultancy:${idOf(consultancyId)}:super-admin`,
```

**Who Joins Which Rooms on Socket Connection (`joinRealtimeRooms`):**
1. **Every user**: `tenant:<tenantId>` and `user:<userId>`.
2. **Consultancy Super Admin (`isConsultancySuperAdmin(user)`)**:
   - Joins `superAdminConsultancy(consultancyId)`, `activityConsultancy`, `studentProgressConsultancy`, `notificationAllPermissionsConsultancy`.
3. **Department Head (`roleInDepartment === "HEAD"` or `dataScope === "DEPARTMENT_ALL"`)**:
   - For each such assigned department: joins `departmentRecords(deptId)`, `departmentNotifications(deptId)`, `departmentHeads(deptId)`.
   - **Does NOT join** `studentProgressConsultancy` or other departments' rooms!
4. **Regular Staff / Counselor (`dataScope === "OWN_ONLY"`)**:
   - Joins **ONLY** `user:<userId>` (and optional `departmentNotifications(deptId)` ONLY for dept-wide announcements, NEVER `departmentRecords` or `studentProgressConsultancy`!).
   - Receives `student:changed` / `task:changed` / `lead-followup:changed` **ONLY when emitted to `user:<team_member>` / `user:<created_by>`** (plus `departmentHeads(deptId)` + `superAdminConsultancy`).
5. **Dynamic Live Re-Sync When Super Admin Updates a Staff Member:**
   - Backend runs:
     1. Increment `user.accessVersion`.
     2. Update active Socket.IO sockets belonging to `user:<targetUserId>` in-place (`resyncSocketRoomsForUser(targetUserId, updatedUser)`) so the socket leaves removed department rooms and joins newly assigned department rooms **immediately without disconnect**!
     3. Emit `staff:access-updated` to `user:<targetUserId>` with `{ accessVersion, reason: "DEPARTMENT_OR_PERMISSION_UPDATED" }`.
   - Frontend (`RealtimeContext.tsx` + `TenantGateProvider.tsx` + `UserContext.tsx`):
     1. Listens for `"staff:access-updated"`.
     2. Re-fetches `GET_ADMIN` (updates `UserContext`) and `refreshSummary()` (updates `TenantGateProvider`).
     3. Resets/refetches active Apollo & TanStack queries (`Sidebar` menu, `Dashboard` KPIs, `Leads`, `Abroad Students`, `Targets` update live in ~200ms!).

---

### 4.4 Cross-Department Lead/Student Handoff Workflow

In real consultancies, work often flows across departments (e.g., **Front Desk / Lead Intake Dept** -> **Australia Counseling Dept** -> **Visa Processing Dept**). How do staff stay synced cleanly without breaking data isolation?

| Handoff Mode | How It Works | Who Sees the Student? |
|---|---|---|
| **Mode A: Hard Transfer (`transferStudentDepartment`)** | Moves `student.department = targetDeptId`, optionally updates `student.team_member = targetCounselorId`, appends to `student.departmentHistory`, logs `Activity` + `ApplicationMilestone`, and notifies `targetCounselor` + `targetDept.head`. | Source counselor loses active pipeline access (or optionally retains read-only entry in a `"Transferred Out"` audit list); Target counselor & Target Dept Head immediately see the student in their dashboard. |
| **Mode B: Multi-Dept Collaboration (`sharedDepartments`)** | Keeps `student.department = primaryDeptId` (e.g. Australia Counseling) and adds `VISA_DEPT_ID` to `student.sharedDepartments` (and optional `secondaryCounselors` / `coAssignees`). | Both the primary counselor and the assigned Visa officer in `VISA_DEPT` see the student; unrelated departments (e.g. UK Desk, IELTS) still see **nothing**. |

---

### 4.5 Real-Time Permission & Department Sync Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor SA as "Super Admin (Browser)"
    participant API as "Apollo GraphQL / Backend"
    participant DB as "MongoDB (CmsUser, Dept)"
    participant Cache as "leadCacheInstance"
    participant IO as "Socket.IO Server"
    actor Staff as "Counselor (Active Tab)"

    SA->>API: "assignUserDepartments(userId, departments, permissions)"
    API->>API: "assertConsultancySuperAdmin(context.user)"
    API->>DB: "Update CmsUser: departmentAssignments, departmentIds, accessVersion + 1"
    DB-->>API: "Updated CmsUser Doc"

    API->>Cache: "invalidateLeadCache(consultancyId)"
    API->>IO: "resyncSocketRoomsForUser(targetUserId, updatedUser)"
    Note over IO: "Socket leaves old dept rooms,\njoins new dept rooms"
    API->>IO: "emitToUser(tenantId, targetUserId, 'staff:access-updated', { accessVersion })"
    API-->>SA: "Success: Staff synced across departments"

    IO-->>Staff: "Event: staff:access-updated"
    Staff->>API: "Refetch GET_ADMIN + GET /tenant-meta/summary"
    API->>DB: "Read fresh CmsUser + Departments"
    DB-->>API: "Fresh User Permissions & Departments"
    API-->>Staff: "Updated UserContext & TenantGateContext"
    Staff->>Staff: "Invalidate Apollo + TanStack Queries\n-> Sidebar, Dept Switcher & Dashboard KPIs re-query"
    Staff->>API: "getDashboard(departmentId) with new user scope"
    API-->>Staff: "Strictly scoped KPIs (No company totals)"
```

---

## 5. Feature 3: Strict Dashboard & Module Data Isolation ("Zero Company Totals Leakage")

### 5.1 Codebase Leak Matrix (Exact Files & Fixes Required)

Every single location in `crown-backend` and `crown-consultancy` where a staff member could currently see company-wide totals or another counselor/department's students MUST be patched:

| File & Function | Current Leak | Exact Required Fix |
|---|---|---|
| `crown-backend/src/services/visibilityScope.js` | Returns `{}` for all `userType === "Consultancy"` regardless of `role`. | Preserve `visibilityScope(ctx, modelName)` for Layer 2 (Branch/SubAgent) so `visibility-scope-matrix.test.mjs` stays valid; add `departmentAndStaffScope(ctx, modelName, options)` + `combinedVisibilityScope(ctx, modelName, options)` as the standard Layer 2 + Layer 3 filter used by all resolvers! |
| `crown-backend/controller/consultancy/resolvers/queries/dashboard.queries.js` (`getDashboard`) | Uses only `visibilityScope(user)`; `University` uses `consultancy: consultancyId`; `totalSubAgents` checks `user.type === "Consultancy"`. | 1. Accept optional `departmentId` argument (validated against user's assigned departments!).<br>2. Replace `ownerFilter` with `buildDataScopeFilter(user, "Student", { departmentId })`.<br>3. Scope `StudentClass`, `UniversityStatus`, `Task`, `Remark` via `buildDataScopeFilter` (for `UniversityStatus` & `StudentClass`, filter by `student: { $in: scopedStudentIds }` or denormalized `department` + `team_member`!).<br>4. Return `totalSubAgents: "0"` (or `null`) and `totalFeeDeposited: "0"` (if user lacks Finance/Abroad View) for non-Super-Admin.<br>5. Add `scopeSummary` metadata to `Dashboard` response (`scopeLevel: "COMPANY" \| "DEPARTMENT" \| "PERSONAL"`, `activeDepartmentIds`). |
| `crown-backend/controller/consultancy/access/student.access.js` (`getVisibleStudentFilter`, `getAbroadStudentVisibilityFilter`) | `getVisibleStudentFilter` has `{ isEnroll: true }`; `getAbroadStudentVisibilityFilter` returns `{ consultancy, isEnroll: true }` for all Consultancy staff. | Remove `{ isEnroll: true }` bypass! Apply `buildDataScopeFilter(user, "Student")` inside both `getVisibleStudentFilter` and `getAbroadStudentVisibilityFilter`. |
| `crown-backend/controller/consultancy/access/lead.access.js` (`getVisibleLeadFilter`, `getLeadListFilter`) | Grants full access if `hasFullLeadAccess(user)` (which includes `hasAllModuleAccess`!). | Replace `hasFullLeadAccess(user)` with `hasCompanyWideDataAccess(user)`; otherwise enforce `department` + (`team_member` / `created_by`) or `HEAD` department scope. |
| `crown-backend/controller/consultancy/resolvers/queries/student.queries.js` (`getProgressTrackerStudents`) | Queries `{ consultancy: organization.consultancy, isEnroll: true }` for all Consultancy staff! | Apply `buildDataScopeFilter(findUser, "Student")` to `filter` so staff only see Progress Tracker rows for their own/department students. |
| `crown-backend/controller/consultancy/resolvers/queries/lead.query-builder.js` (`buildLeadsTrackerFilter`, `fetchCachedLeadFacetsAndAssignees`) | `staffOptions` lists all consultancy staff; `assignees` facet can leak other staff; `Remark` count uses `orgScope`. | Scope `staffOptions` and `assignees` to users within the actor's visible departments (or only self for `OWN_ONLY` staff). Scope `Remark` & `Student` counts via `buildDataScopeFilter`. |
| `crown-backend/controller/consultancy/resolvers/queries/finance.queries.js` (`getCommission`, `getIncom`, `getExpenses`, `getAllInvoice`, `getPaginated*`) | Uses only `visibilityScope(findUser)` -> Consultancy staff with `Income`/`Commission`/`Expenses` see entire company ledger! | Enforce module permission check **AND** `buildDataScopeFilter(findUser, "Finance", { departmentId })` (only Super Admin or explicitly authorized Finance Dept Head sees full finance totals; regular staff see only records `created_by: user._id` or linked to their students/department). |
| `crown-backend/controller/consultancy/resolvers/queries/class.queries.js` (`getClasses`, `getClassStats`) | `getClassStats` sets `{ consultancy: findUser.id }` for all Consultancy users! | Filter `Class` and `StudentClass` by `buildDataScopeFilter(findUser, "Class")` (`department IN user.departmentIds`). |
| `crown-backend/controller/consultancy/resolvers/queries/search.queries.js` (`globalSearch`) | Uses `getVisibleLeadFilter` + `getAbroadStudentVisibilityFilter` + `visibilityScope`. | Once `getVisibleLeadFilter` & `getAbroadStudentVisibilityFilter` enforce Layer 3, `globalSearch` automatically isolates students/leads; also verify `University` search respects module permission. |
| `crown-backend/controller/consultancy/resolvers/queries/activity.queries.js` & `access/auth.access.js` | `getAuthorizedActivityUser` checks `isSuperAdminUser(user)` (which currently passes for Branch `Super Admin`!). | Update to `isConsultancySuperAdmin(user)` (or allow Dept Head to view **only their own department's** activities if permitted; regular staff cannot view org audit logs). Also scope `getTodayAbroadStudentActivities` (`activity.queries.js` L146) by `buildDataScopeFilter(user, "Student")`! |
| `crown-backend/controller/consultancy/resolvers/queries/notification.queries.js` & `notification.access.js` | `getNotificationAudienceFilter` gives all `admin` full company notifications (`isReadByAdmin` shared boolean). | Scope `admin` notifications to their assigned departments (`$or: [{ department: { $in: deptIds } }, { recipient: user._id }]`), and track per-user read state (`readByUsers`) for staff/dept heads. |
| `crown-consultancy/src/app/dashboard/page.tsx` & `src/app/dashboard/reports/page.tsx` | `reports/page.tsx` fires `GET_DASHBOARD`, `GET_INCOME`, `GET_EXPENSE`, `GET_COMMISSION`, `GET_SCOPED_LEADS`, `GET_PROGRESS_TRACKER_STUDENTS` unconditionally; `dashboard/page.tsx` renders all 5 KPI cards for everyone. | 1. Guard `/dashboard/reports` behind permission + role check.<br>2. In `dashboard/page.tsx`, pass `departmentId` variable to `GET_DASHBOARD`, hide cards whose module permission the user lacks (e.g., hide `Fees Deposited` if no `Income`/`Abroad Application` permission), display clear `"My Scope"` vs `"Department Scope"` vs `"Company Overview"` indicator, and render **My Targets** card! |

---

### 5.2 Unified 3-Layer Query Scope Engine (`buildDataScopeFilter`)

Create a single, centralized, unit-tested service: `crown-backend/src/services/departmentScope.js`.

```js
// Conceptual design for crown-backend/src/services/departmentScope.js

/**
 * Computes the complete MongoDB filter combining:
 * - Layer 2: visibilityScope(user, modelName) [Branch / SubAgent]
 * - Layer 3: Department + Personal Ownership [SuperAdmin vs Dept Head vs Counselor]
 *
 * @param {object} user - Fresh CmsUser document
 * @param {string} modelName - "Student" | "Task" | "Remark" | "Class" | "Finance" | "Milestone" | "Activity" | "Department"
 * @param {{ requestedDepartmentId?: string | null }} [options]
 * @returns {object} MongoDB query filter
 */
export function buildDataScopeFilter(user, modelName, { requestedDepartmentId = null } = {}) {
  const layer2 = visibilityScope(user, modelName);

  // 1. Sub-Agent & Branch logins remain isolated by Layer 2 (+ optional branch-level dept filter if configured)
  if (user.type === "Sub Agent" || user.type === "Branch") {
    return layer2;
  }

  // 2. Consultancy Super Admin / Workspace Owner: sees full consultancy, with optional department drill-down
  if (isConsultancySuperAdmin(user)) {
    const base = { ...layer2, consultancy: user.id };
    if (requestedDepartmentId && requestedDepartmentId !== "ALL") {
      return { ...base, department: toObjectId(requestedDepartmentId) };
    }
    return base;
  }

  // 3. Admin with explicit ALL_ORG override (only if Super Admin explicitly enabled globalDataScope === "ALL_ORG")
  if (isAdminUser(user) && user.globalDataScope === "ALL_ORG") {
    const base = { ...layer2, consultancy: user.id };
    if (requestedDepartmentId && requestedDepartmentId !== "ALL") {
      return { ...base, department: toObjectId(requestedDepartmentId) };
    }
    return base;
  }

  // 4. All Department-Scoped Admins & Counselors/Staff (NEVER see company-wide totals!)
  const assignments = Array.isArray(user.departmentAssignments) ? user.departmentAssignments : [];

  // Validate requestedDepartmentId so a user CANNOT spoof another department's ID in GraphQL variables!
  const allowedDeptIds = assignments.map((a) => String(a.department));
  if (requestedDepartmentId && requestedDepartmentId !== "ALL") {
    if (!allowedDeptIds.includes(String(requestedDepartmentId))) {
      // Fail closed: requesting an unauthorized department returns 0 records (no leakage!)
      return { _id: { $exists: false } };
    }
  }

  const activeAssignments =
    requestedDepartmentId && requestedDepartmentId !== "ALL"
      ? assignments.filter((a) => String(a.department) === String(requestedDepartmentId))
      : assignments;

  // Fail-closed fallback for staff with NO department assigned yet:
  // They ONLY see records directly assigned to or created by themselves, NEVER company totals.
  if (activeAssignments.length === 0) {
    return buildPersonalOnlyFilter(user, modelName);
  }

  const headDeptIds = activeAssignments
    .filter((a) => a.dataScope === "DEPARTMENT_ALL" || a.roleInDepartment === "HEAD")
    .map((a) => toObjectId(a.department))
    .filter(Boolean);

  const ownDeptIds = activeAssignments
    .filter((a) => a.dataScope !== "DEPARTMENT_ALL" && a.roleInDepartment !== "HEAD")
    .map((a) => toObjectId(a.department))
    .filter(Boolean);

  const clauses = [];

  if (headDeptIds.length > 0) {
    clauses.push(buildDepartmentClause(modelName, headDeptIds));
  }

  if (ownDeptIds.length > 0) {
    clauses.push({
      $and: [
        buildDepartmentClause(modelName, ownDeptIds),
        buildPersonalOnlyFilter(user, modelName),
      ],
    });
  }

  if (clauses.length === 0) return { _id: { $exists: false } };
  if (clauses.length === 1) return { ...layer2, ...clauses[0] };
  return { ...layer2, $or: clauses };
}
```

#### Model-Specific Ownership Clauses (`buildPersonalOnlyFilter` & `buildDepartmentClause`)

- **`Student` (Leads & Abroad Students)**:
  - `buildDepartmentClause`: `{ $or: [{ department: { $in: deptIds } }, { sharedDepartments: { $in: deptIds } }] }`
  - `buildPersonalOnlyFilter`: `{ $or: [{ team_member: user._id }, { created_by: user._id }] }`
- **`Task`**:
  - `buildDepartmentClause`: `{ department: { $in: deptIds } }`
  - `buildPersonalOnlyFilter`: `{ $or: [{ assignTo: user._id }, { assignBy: user._id }] }`
- **`Remark`**:
  - `buildDepartmentClause`: `{ department: { $in: deptIds } }`
  - `buildPersonalOnlyFilter`: `{ $or: [{ team_member: user._id }, { created_by: user._id }, { logged_by: user._id }] }`
- **`ApplicationMilestone`**:
  - `buildDepartmentClause`: `{ department: { $in: deptIds } }`
  - `buildPersonalOnlyFilter`: `{ $or: [{ creditedUser: user._id }, { user: user._id }] }`
- **`Class` / `StudentClass`**:
  - `buildDepartmentClause`: `{ department: { $in: deptIds } }`
  - `buildPersonalOnlyFilter` (if `Class` has `instructorUser` or `department` match): `{ department: { $in: deptIds } }` (classes are department resources).
- **`Incom` / `Expenses` / `Commission` / `Invoice`**:
  - `buildDepartmentClause`: `{ department: { $in: deptIds } }`
  - `buildPersonalOnlyFilter`: `{ created_by: user._id }` (and for `UniversityStatus` fee deposits: `{ student: { $in: scopedStudentIds } }`).

> **Security Guarantee on ID Spoofing:**
> If Counselor A tries to pass `filter: { departmentId: "DEPT_B_ID" }` or `filter: { assignee: "OTHER_COUNSELOR_ID" }` or calls `getStudentsById(id: "OTHER_DEPT_STUDENT_ID")`, `buildDataScopeFilter` intersects/validates against `user.departmentAssignments` and `user._id` — returning `{ _id: { $exists: false } }` or throwing `ForbiddenError("Not Found!")` (matching `assertRecordInScope`'s non-leakage convention).

---

### 5.3 Dashboard KPI & Widget Isolation Specification

How `/dashboard` (`dashboard/page.tsx`) renders for each user role:

| Dashboard Element | Super Admin (`isConsultancySuperAdmin`) | Department Head (`DEPARTMENT_ALL` in Dept A) | Counselor / Staff (`OWN_ONLY` in Depts A & B) |
|---|---|---|---|
| **Header Filter Bar** | `[All Branches v]` `[All Depts v]` `[All Staff v]` `[Period v]` | `[All My Depts v \| Dept A]` `[Staff in Dept A v]` `[Period v]` | `[All My Depts v \| Dept A \| Dept B]` `[Period v]` + Scope Pill: *"Showing your assigned records only"* |
| **Card 1: Total Leads** | Company total leads (or filtered) | Total leads in Dept A | **My Leads only** (`team_member` or `created_by` in Depts A & B) |
| **Card 2: Abroad Students** | Company total enrolled abroad | Enrolled abroad students in Dept A | **My Abroad Students only** (in Depts A & B) |
| **Card 3: Fees Deposited** | Company total `tuition.feeDepo` | Dept A students' `tuition.feeDepo` (if permitted) | **My students' `tuition.feeDepo`** (hidden if user lacks `Abroad Application` / `Income` view!) |
| **Card 4: Active Tasks** | All org tasks | Tasks in Dept A | **My Tasks only** (`assignTo` or `assignBy` = me) |
| **Card 5: Total Universities** | Company universities | Universities (read-only catalog) | **Replaced or Hidden** for staff — e.g. replaced with **My Target Achievement %** card! |
| **Leads Overview & Source Charts** | Company-wide trends | Dept A trends | **My Leads trend & sources only** |
| **Destination & Progress Tracker** | All abroad students | Dept A abroad students | **My Abroad Students' progress only** |
| **Today Follow-ups & Remarks** | All staff follow-ups | Dept A follow-ups | **My Follow-ups & Remarks only** |
| **Recent Lead & Audit Activities** | Visible (`hasSuperAdminAccess`) | Optional Dept A feed (or hidden) | **Completely Hidden** (`skip: !isConsultancySuperAdmin`) |
| **Target Progress Panel (NEW)** | Company + All Depts + Leaderboard | Dept A Target + Dept Staff Progress | **My Targets & Student-Wise Checklist only** |

---

### 5.4 Data Isolation Decision Flowchart

```mermaid
flowchart TD
    Q["Query: getDashboard / getPaginatedLeads /\ngetPaginatedStudents / getProgressTrackerStudents"] --> Extract["Extract authenticated CmsUser\n+ optional requestedDepartmentId"]
    Extract --> CheckType{"User Type?"}

    CheckType -- "Branch / Sub-Agent" --> Layer2Only["Apply Layer 2 visibilityScope(user)\n{ branch } or { sub_agent }"]
    CheckType -- "Consultancy" --> CheckSA{"isConsultancySuperAdmin(user)\nOR (Admin + ALL_ORG)?"}

    CheckSA -- "Yes" --> OptDept{"requestedDepartmentId\nprovided?"}
    OptDept -- "No / ALL" --> FullFilter["Filter: { consultancy: user.id }\n(Full Company Totals Allowed)"]
    OptDept -- "Specific Dept" --> SpecDept["Filter: { consultancy: user.id,\ndepartment: requestedDepartmentId }"]

    CheckSA -- "No (Staff / Dept-Scoped Admin)" --> ValidateReqDept{"requestedDepartmentId\nin user.departmentIds?"}
    ValidateReqDept -- "Requested unauthorized Dept" --> EmptyFail["FAIL CLOSED:\nReturn { _id: { $exists: false } } / Empty Dashboard"]
    ValidateReqDept -- "Valid / ALL My Depts" --> HasDepts{"user.departmentAssignments\nlength > 0?"}

    HasDepts -- "0 Depts Assigned" --> StrictSelf["Filter: ONLY { team_member: user._id }\nOR { created_by: user._id }\n(Zero company totals!)"]
    HasDepts -- "1+ Depts Assigned" --> BuildPerDept["For each active assignment:\n- If HEAD / DEPARTMENT_ALL -> { department: deptId }\n- If COUNSELOR / OWN_ONLY -> { department: deptId,\n  $or: [team_member: user._id, created_by: user._id] }"]

    BuildPerDept --> CombineOr["Combine clauses with $or\n+ Apply Date/Status/Search filters"]
    Layer2Only --> RunQuery["Execute DB Query + Aggregate"]
    FullFilter --> RunQuery
    SpecDept --> RunQuery
    StrictSelf --> RunQuery
    CombineOr --> RunQuery
```

---

## 6. Feature 4: Target Setting & Student-Wise Result Tracking Engine

### 6.1 Target Architecture & KPI Catalog

Super Admin (and optionally a Department Head for staff inside their own department, if delegated by Super Admin) can set **Time-Bound Targets** at two levels:
1. **Individual Counselor Target (`assigneeType: "USER"`)**: Bound to `(user, department, period)` — e.g. *"Counselor Ram in Australia Desk for Sep 2026 Intake: 25 Leads Converted, 15 Offers, 10 Visas Granted"*.
2. **Department Target (`assigneeType: "DEPARTMENT"`)**: Bound to `(department, period)` — e.g. *"Australia Desk total goal for Q4 2026: 50 Visas Granted"*.

#### Supported Target KPI Metrics Mapped to Existing Codebase Data

| `metricKey` | Human Label | Exact Source Model & Qualifying Condition in Existing Codebase |
|---|---|---|
| `LEADS_CREATED` | New Leads Added | `Student` where `createdAt` in `[startDate, endDate)` and `isDirectApplication !== true` (matches `company-report.service.js`) |
| `FOLLOWUPS_CONNECTED` | Connected Follow-ups | `Remark` where `createdAt` in `[startDate, endDate)` and `contactResult === "CONNECTED"` |
| `LEADS_CONVERTED` | Leads Converted to Application | `Student` where `convertedAt` in `[startDate, endDate)` and `isEnroll === true` (or `ApplicationMilestone.action === "lead_converted"`) |
| `DOCUMENTS_COMPLETED` | Student Documents Completed | `ApplicationMilestone` where `action === "documents_complete"` (via `isDocumentsCompleteStatus` in `student-status.mutations.js`) |
| `APPLICATIONS_SUBMITTED` | Applications Submitted | `ApplicationMilestone` where `action === "application_submitted"` (or `StudentStatus.application_status` completed/applied) |
| `OFFERS_RECEIVED` | University Offers Received | `ApplicationMilestone` where `action === "offer_received"` (emitted when `UniversityStatus.offer.status` becomes `"Offer Received"` / `"Conditional Offer"` / `"Unconditional Offer"`) |
| `TUITION_PAID` | Tuition Fees Paid (Count) | `ApplicationMilestone` where `action === "tuition_paid"` (when `UniversityStatus.tuition` transitions to paid/partial paid) |
| `VISA_APPLIED` | Visas Applied | `ApplicationMilestone` where `action === "visa_applied"` |
| `VISA_GRANTED` | Visas Granted / Approved | `ApplicationMilestone` where `action === "visa_received"` (via `getVisaMilestoneAction`) |
| `ENROLLED` | Final Enrollments | `ApplicationMilestone` where `action === "student_enrolled"` (when `UniversityStatus.enroll.status` matches `"Yes"` / `"Enrolled"`) |
| `TUITION_DEPOSITED_AMOUNT` | Tuition Deposit Amount (NPR/FX) | Sum of numeric `UniversityStatus.tuition.feeDepo` across qualifying students in period |

---

### 6.2 Student-Wise Attribution & Anti-Double-Counting Rules

To answer **"tyo anusar ko result aayo ki nai student-wise"** accurately and without disputes when students are transferred or edited multiple times:

1. **Expand `ApplicationMilestone` (`application-milestone.service.js`)**:
   - Currently `APPLICATION_MILESTONES` only records 4 actions (`visa_applied`, `visa_received`, `visa_rejected`, `documents_complete`), and `UniversityStatus.offer` / `StudentStatus.application_status` / `UniversityStatus.enroll` do NOT record milestones!
   - Expand `APPLICATION_MILESTONES` to cover the entire student lifecycle:
     - `lead_converted`
     - `documents_complete`
     - `application_submitted`
     - `offer_received`
     - `tuition_paid`
     - `visa_applied`
     - `visa_received`
     - `visa_rejected`
     - `student_enrolled`
   - In `recordApplicationMilestone({ user, student, action, description, metadata })`:
     - Fetch/resolve `student.department` and `student.team_member`!
     - Store:
       - `user`: actor who clicked save (`findUser._id`)
       - `creditedUser`: `student.team_member || user._id || student.created_by` (see Attribution Policy below)
       - `department`: `student.department || user.primaryDepartment`
       - `metadata`: `{ universityName, country, intake, offerType, feeAmount, statusValue }`
2. **Idempotent Student-Per-Milestone Deduplication**:
   - Just like `company-report.service.js` (L211-218) deduplicates `${studentId}:${action}`, Target achievement **counts unique students per milestone within the target period**!
   - Example: If a staff member accidentally toggles Student Ram's visa status `Pending -> Granted -> Pending -> Granted`, Student Ram only counts **once (1)** toward `VISA_GRANTED` for that period!
   - Wait — what if a visa is updated to `Rejected` after `Granted`? Because we query the **latest effective status** OR check net outcome on `UniversityStatus`/`StudentStatus` alongside `ApplicationMilestone`, a student whose latest visa status is `Rejected` is flagged as `REVERSED / REJECTED` and excluded from `VISA_GRANTED`!
3. **Configurable Attribution Policy (`Target.attributionPolicy`)**:
   - **`CURRENT_STUDENT_OWNER` (Recommended Default for Consultancies):** Credit goes to the student's assigned counselor (`Student.team_member`, falling back to `created_by`) in `Student.department` at the time the milestone occurred. *(Why? If a Visa Officer updates the status on behalf of Counselor Ram's student, Counselor Ram still gets credit for their student's visa, OR if `MILESTONE_ACTOR` is selected for Visa Dept targets, the Visa Officer gets credit!)*
   - **`MILESTONE_ACTOR`:** Credit goes to `ApplicationMilestone.user` (whoever performed the milestone action — ideal for **Documentation/Visa Processing Departments**!).
   - **`HYBRID_BY_DEPT`:** Counseling/Destination Depts use `CURRENT_STUDENT_OWNER`; Visa/Documentation Depts use `MILESTONE_ACTOR`.

---

### 6.3 Mongoose Schema Designs (`Target`, `ApplicationMilestone` Extensions)

#### New Model: `crown-backend/models/consultancy/Target.js`

```js
import pkg from "mongoose";
import { tenantScope } from "../../src/plugins/tenantScope.js";

const { Schema, model, models } = pkg;

const TargetMetricSchema = new Schema(
  {
    metricKey: {
      type: String,
      required: true,
      enum: [
        "LEADS_CREATED",
        "FOLLOWUPS_CONNECTED",
        "LEADS_CONVERTED",
        "DOCUMENTS_COMPLETED",
        "APPLICATIONS_SUBMITTED",
        "OFFERS_RECEIVED",
        "TUITION_PAID",
        "VISA_APPLIED",
        "VISA_GRANTED",
        "ENROLLED",
        "TUITION_DEPOSITED_AMOUNT",
      ],
    },
    label: { type: String, default: "" },
    targetValue: { type: Number, required: true, min: 0 },
    weightage: { type: Number, default: 100, min: 0, max: 100 }, // For weighted overall score
    unit: { type: String, enum: ["COUNT", "CURRENCY"], default: "COUNT" },
  },
  { _id: false }
);

const TargetSchema = new Schema(
  {
    consultancy: {
      type: Schema.Types.ObjectId,
      ref: "Consultancy",
      required: true,
      index: true,
    },
    branch: {
      type: Schema.Types.ObjectId,
      ref: "Branch",
      default: null,
    },
    department: {
      type: Schema.Types.ObjectId,
      ref: "Department",
      required: true,
      index: true,
    },
    assigneeType: {
      type: String,
      enum: ["USER", "DEPARTMENT"],
      required: true,
      default: "USER",
    },
    assigneeUser: {
      type: Schema.Types.ObjectId,
      ref: "CmsUser",
      default: null, // Required when assigneeType === "USER"
      index: true,
    },

    title: { type: String, required: true, trim: true }, // e.g., "Sep 2026 Intake - Australia Target"
    periodType: {
      type: String,
      enum: ["MONTHLY", "QUARTERLY", "INTAKE", "YEARLY", "CUSTOM"],
      required: true,
    },
    intakeLabel: { type: String, default: "" }, // Optional filter e.g. "Sep 2026"
    targetCountry: { type: String, default: "" }, // Optional country filter e.g. "Australia"
    startDate: { type: Date, required: true, index: true },
    endDate: { type: Date, required: true, index: true },

    attributionPolicy: {
      type: String,
      enum: ["CURRENT_STUDENT_OWNER", "MILESTONE_ACTOR"],
      default: "CURRENT_STUDENT_OWNER",
    },

    metrics: {
      type: [TargetMetricSchema],
      validate: [(arr) => Array.isArray(arr) && arr.length > 0, "At least one metric is required"],
    },

    notes: { type: String, default: "" },
    status: {
      type: String,
      enum: ["ACTIVE", "COMPLETED", "ARCHIVED"],
      default: "ACTIVE",
      index: true,
    },

    createdBy: { type: Schema.Types.ObjectId, ref: "CmsUser", required: true },
    updatedBy: { type: Schema.Types.ObjectId, ref: "CmsUser", default: null },
  },
  { timestamps: true }
);

TargetSchema.index({ tenantId: 1, department: 1, assigneeUser: 1, startDate: 1, endDate: 1 });
TargetSchema.index({ tenantId: 1, assigneeUser: 1, status: 1 });

TargetSchema.plugin(tenantScope);

export const Target = models.Target || model("Target", TargetSchema);
```

---

### 6.4 Target Progress, Pace & Student-Wise Breakdown Algorithms

#### A. Live Achievement & Pace Calculation (`target.service.js`)

For a given `Target` document and `now = new Date()`:

1. **Elapsed Time Ratio:**
   $$\text{elapsedRatio} = \text{clamp}\left(\frac{\min(\text{now}, \text{endDate}) - \text{startDate}}{\text{endDate} - \text{startDate}}, 0, 1\right)$$
2. **Expected Pace Value:**
   $$\text{expectedAtNow} = \text{targetValue} \times \text{elapsedRatio}$$
3. **Actual Achieved (`achievedValue`):**
   - Count unique qualifying `Student._id` values matching the target's `(department, assigneeUser/policy, [startDate, endDate], optional intakeLabel/targetCountry)`!
4. **Result Status Classification:**
   - `EXCEEDED`: `achievedValue > targetValue`
   - `ACHIEVED`: `achievedValue === targetValue` (and `targetValue > 0`)
   - `MISSED`: `now > endDate && achievedValue < targetValue`
   - `ON_TRACK`: `now <= endDate && achievedValue >= expectedAtNow * 0.85`
   - `AT_RISK`: `now <= endDate && achievedValue >= expectedAtNow * 0.50`
   - `BEHIND`: `now <= endDate && achievedValue < expectedAtNow * 0.50`
5. **Weighted Overall Score:**
   $$\text{overallScore} = \frac{\sum_i \min\left(\frac{\text{achieved}_i}{\text{target}_i}, 1.2\right) \times \text{weightage}_i}{\sum_i \text{weightage}_i} \times 100$$

#### B. Student-Wise Result Breakdown Query (`getTargetStudentBreakdown(targetId, metricKey?)`)

When clicking any target (or opening a counselor's target detail page), the backend returns **every student in scope** with per-student verification:

```ts
type TargetStudentRow = {
  studentId: string;
  studentCode: string;      // Student.student_id
  fullName: string;
  phoneNumber: string;
  departmentName: string;
  country: string;
  university: string;
  intake: string;
  assignedCounselorName: string;
  currentStageLabel: string; // Reuses DETAILED_STAGES_CONFIG (e.g. "Offer Status", "VISA Status")
  currentStageColor: string;
  // Student-wise milestone timeline:
  milestones: Array<{
    metricKey: string;       // e.g. "LEADS_CONVERTED", "OFFERS_RECEIVED", "VISA_GRANTED"
    achieved: boolean;
    achievedAt: string | null;
    creditedToName: string | null;
    countedForTarget: boolean; // True if achieved inside [startDate, endDate] AND matches attributionPolicy
    reason: string;          // e.g., "Counted (Visa Granted on 2026-09-14)", "Excluded (Outside date window)", "Pending (Currently at CAS Stage)"
  }>;
  pipelineStatus: "ACHIEVED_TARGET_GOAL" | "IN_PIPELINE" | "DROPPED_OR_REJECTED";
};
```

**Why this solves the user's exact request ("result aayo ki nai student wise"):**
- The Super Admin (or the Counselor themselves for their own students) can immediately see:
  - *"Target was 10 Visa Grants -> 7 Achieved (`[Student A, Student B, ..., Student G]`), 3 Pending in Pipeline (`[Student H at CAS, Student I at Visa Applied, Student J at Tuition Paid]`), 1 Rejected (`[Student K]`)."*
  - Each row links straight to `/dashboard/abroad_student/view/[studentId]`!
  - Zero guesswork: every KPI count is 100% traceable back to real student documents.

---

### 6.5 Target Setting & Student-Wise Verification Workflow Flowchart

```mermaid
flowchart TD
    Start(["Super Admin opens /dashboard/targets"]) --> CreateTarget["Select Department + Counselor (or Dept Goal)\n+ Period (Monthly / Intake / Custom)\n+ Attribution Policy (Owner vs Actor)\n+ Metrics (Converted: 20, Offers: 15, Visa: 10)"]
    CreateTarget --> SaveTarget["Mutation: createOrUpdateTarget\nSave Target Doc + Emit 'target:changed' to User/Dept"]

    SaveTarget --> DailyOps["Daily Staff Operations on Students:\n1. Create/Follow-up Lead\n2. Convert Lead -> Abroad Student\n3. Complete Docs / Submit App\n4. Update Offer / Tuition / Visa / Enroll"]

    DailyOps --> EmitMilestone["Mutations call recordApplicationMilestone()\nStamps: student, department, user (actor),\ncreditedUser (team_member or actor), action, metadata"]

    EmitMilestone --> LiveEval["Target Evaluation Service\nQuery Target + Deduplicated Milestones + Student Pipeline"]
    LiveEval --> CalcStatus{"Compare achieved vs target & pace"}

    CalcStatus -- "achieved >= target" --> StatusWin["Status: ACHIEVED / EXCEEDED"]
    CalcStatus -- "active & >= 85% pace" --> StatusTrack["Status: ON_TRACK"]
    CalcStatus -- "active & < 85% pace" --> StatusRisk["Status: AT_RISK / BEHIND\n+ Count In-Pipeline Students"]
    CalcStatus -- "past endDate & < target" --> StatusMiss["Status: MISSED"]

    StatusWin --> Drilldown["Student-Wise Breakdown Drawer / Table:\nLists every student, stage badge, milestone checkmarks,\ncounted/excluded reason, and clickable student link"]
    StatusTrack --> Drilldown
    StatusRisk --> Drilldown
    StatusMiss --> Drilldown
```

---

### 6.6 Student-Wise Result Attribution State & Pipeline Diagram

```mermaid
stateDiagram-v2
    [*] --> LeadCreated : "Student created (LEADS_CREATED)"
    LeadCreated --> ConnectedFollowUp : "Remark contactResult = CONNECTED\n(FOLLOWUPS_CONNECTED)"
    ConnectedFollowUp --> ConvertedToAbroad : "convertLeadToAbroad\n(LEADS_CONVERTED)"
    ConvertedToAbroad --> DocsCompleted : "StudentStatus.document_status = Complete\n(DOCUMENTS_COMPLETED)"
    DocsCompleted --> ApplicationSubmitted : "StudentStatus.application_status = Completed\n(APPLICATIONS_SUBMITTED)"
    ApplicationSubmitted --> OfferReceived : "UniversityStatus.offer.status = Offer Received\n(OFFERS_RECEIVED)"
    OfferReceived --> TuitionPaid : "UniversityStatus.tuition paid\n(TUITION_PAID)"
    TuitionPaid --> VisaApplied : "UniversityStatus/StudentStatus visa = Applied\n(VISA_APPLIED)"
    VisaApplied --> VisaGranted : "Visa = Granted/Received\n(VISA_GRANTED)"
    VisaApplied --> VisaRejected : "Visa = Rejected\n(Excluded from Visa Granted, flagged in Student Breakdown)"
    VisaGranted --> Enrolled : "UniversityStatus.enroll.status = Yes\n(ENROLLED)"
    Enrolled --> [*]
```

---

## 7. GraphQL API, SaaS Contract & Socket Events Blueprint

### 7.1 New GraphQL TypeDefs (`department-target.typedefs.js`)

```graphql
enum DepartmentCategory {
  COUNSELING
  ADMISSIONS_VISA
  TEST_PREP
  LEAD_INTAKE
  FINANCE
  MARKETING
  OPERATIONS
  CUSTOM
}

enum DepartmentMemberRole {
  HEAD
  SUPERVISOR
  COUNSELOR
  STAFF
}

enum DataScopeMode {
  OWN_ONLY
  DEPARTMENT_ALL
}

enum GlobalDataScope {
  OWN_ONLY
  DEPARTMENT_SCOPED
  ALL_ORG
}

enum TargetPeriodType {
  MONTHLY
  QUARTERLY
  INTAKE
  YEARLY
  CUSTOM
}

enum TargetMetricKey {
  LEADS_CREATED
  FOLLOWUPS_CONNECTED
  LEADS_CONVERTED
  DOCUMENTS_COMPLETED
  APPLICATIONS_SUBMITTED
  OFFERS_RECEIVED
  TUITION_PAID
  VISA_APPLIED
  VISA_GRANTED
  ENROLLED
  TUITION_DEPOSITED_AMOUNT
}

enum TargetAttributionPolicy {
  CURRENT_STUDENT_OWNER
  MILESTONE_ACTOR
}

type DepartmentPermissionTemplate {
  module: String!
  permission: [String!]!
}

type Department {
  _id: String!
  consultancy: String!
  branch: String
  branchName: String
  name: String!
  code: String!
  category: DepartmentCategory!
  description: String
  color: String
  icon: String
  head: String
  headName: String
  defaultMemberDataScope: DataScopeMode!
  defaultModulePermissions: [DepartmentPermissionTemplate!]!
  allowedModules: [String!]!
  routingCountries: [String!]!
  routingInquiryFor: [String!]!
  isDefault: Boolean!
  isActive: Boolean!
  memberCount: Int
  studentCount: Int
  createdAt: Date!
  updatedAt: Date!
}

type UserDepartmentAssignment {
  department: String!
  departmentName: String
  departmentCode: String
  departmentColor: String
  roleInDepartment: DepartmentMemberRole!
  dataScope: DataScopeMode!
  isPrimary: Boolean!
}

type TargetMetricProgress {
  metricKey: TargetMetricKey!
  label: String!
  targetValue: Float!
  achievedValue: Float!
  remainingValue: Float!
  achievementPct: Float!
  expectedPacePct: Float!
  pipelineCandidateCount: Int!
  weightage: Float!
  unit: String!
  status: String!
}

type Target {
  _id: String!
  department: String!
  departmentName: String
  assigneeType: String!
  assigneeUser: String
  assigneeUserName: String
  title: String!
  periodType: TargetPeriodType!
  intakeLabel: String
  targetCountry: String
  startDate: Date!
  endDate: Date!
  attributionPolicy: TargetAttributionPolicy!
  overallScore: Float!
  overallStatus: String!
  metrics: [TargetMetricProgress!]!
  notes: String
  status: String!
  createdAt: Date!
  updatedAt: Date!
}

type StudentTargetMilestone {
  metricKey: TargetMetricKey!
  achieved: Boolean!
  achievedAt: Date
  creditedToUserId: String
  creditedToName: String
  countedForTarget: Boolean!
  reason: String!
}

type TargetStudentRow {
  studentId: String!
  studentCode: String
  fullName: String!
  phoneNumber: String
  departmentName: String
  country: String
  university: String
  intake: String
  assignedCounselorName: String
  currentStageLabel: String!
  currentStageColor: String!
  pipelineStatus: String!
  milestones: [StudentTargetMilestone!]!
}

type TargetStudentBreakdown {
  target: Target!
  totalStudentsEvaluated: Int!
  countedStudentsCount: Int!
  inPipelineStudentsCount: Int!
  students: [TargetStudentRow!]!
}
```

### 7.2 Queries & Mutations + `operationFeatureMap.js` Registrations

Every new operation MUST be registered in `crown-backend/src/services/operationFeatureMap.js` so `subscriptionGate` and automated contract tests remain consistent:

| Operation | Kind | Feature Key | Authorization Rule |
|---|---|---|---|
| `getDepartments`, `getDepartmentById` | Query | `"core"` | Any authenticated user sees **only their assigned departments**; Super Admin sees all. |
| `createOrUpdateDepartment`, `deleteDepartment`, `assignUsersToDepartment` | Mutation | `"core"` | **Consultancy Super Admin ONLY** (`isConsultancySuperAdmin`). |
| `assignUserDepartments` | Mutation | `"core"` | **Consultancy Super Admin ONLY**. |
| `transferStudentDepartment` | Mutation | `"STUDENTS"` | Super Admin, or Dept Head / Staff transferring out of their own authorized department. |
| `getDashboard(year, month, leadOverviewPeriod, dashboardPeriod, departmentId)` | Query | `"core"` | Scoped by `buildDataScopeFilter` (adds optional `departmentId` parameter). |
| `getTargets(filter)` | Query | `"REPORTS"` (or `"core"`) | Super Admin sees all; Dept Head sees dept targets; Staff sees **only own targets**. |
| `getTargetStudentBreakdown(targetId, metricKey, search, page, pageSize)` | Query | `"REPORTS"` (or `"core"`) | Super Admin sees all; Dept Head sees dept students; Staff sees **only own students**! |
| `createOrUpdateTarget`, `deleteTarget` | Mutation | `"REPORTS"` (or `"core"`) | **Consultancy Super Admin** (or Dept Head for own dept if explicitly allowed by Super Admin). |
| `"staff:access-updated"` | Socket Event | `"core"` | Emitted strictly to `user:<userId>` room when role/permissions/departments change. |
| `"target:changed"` | Socket Event | `"REPORTS"` (or `"core"`) | Emitted to `user:<assigneeUserId>`, `department:<deptId>:heads`, `superAdminConsultancy`. |

---

## 8. Phased Implementation Roadmap, Migration & Testing Checklist

### Phase 1: Foundation & Security Hardening (Zero Behavioral Regression for Existing Tenants)
1. **Fix Privilege Check**: Add `isConsultancySuperAdmin(user)` in `crown-backend/controller/consultancy/helpers/role.helper.js` and `crown-consultancy/src/utils/permissions.ts` so Branch `Super Admin` logins never gain Consultancy Super Admin rights.
2. **Separate Module Access vs Data Scope**: Decouple `hasFullLeadAccess` from `hasAllModuleAccess` in `permission.access.js` and `permissions.ts`. Introduce `hasCompanyWideDataAccess(user)`.
3. **Create `Department` Model & Extend `CmsUser`**:
   - Create `crown-backend/models/consultancy/Department.js`.
   - Register `"Department"` and `"Target"` in `crown-backend/src/models/tenantModelRegistry.js` (`TENANT_MODELS`) and `crown-backend/src/models/loadAllModels.js`.
   - Add `departmentAssignments`, `departmentIds`, `primaryDepartment`, `globalDataScope`, `accessVersion` to `CmsUser.js`.
4. **Update `saas-docs/contract/saas-contract.ts`**: Add department summary fields to `TenantMetaSummary["user"]` and run `node saas-docs/scripts/sync-contract.mjs` + `node scripts/verify-contract-integrity.mjs`.

### Phase 2: Super-Admin Department CRUD & Multi-Department Assignment UI + Sync
1. **Backend Resolvers**: Implement `department.queries.js` & `department.mutations.js` gated strictly by `isConsultancySuperAdmin`.
2. **User Assignment Locking**: Update `user.mutations.js` (`createAndUpdateUser`) so only Consultancy Super Admin can assign `role = "super admin"`, `departmentAssignments`, or `globalDataScope`, and increment `accessVersion` on every change.
3. **4-Layer Sync Wiring**:
   - Update `tenantMeta.js` (`handleGetSummary`) & `auth.queries.js` (`getLogedInUser`, `getUserById`, `getPaginatedUsers`).
   - Update `lead-cache.service.js` (`buildLeadCacheKey` includes `accessVersion` + `deptIdsHash`).
   - Update `services/socket.js` (`department:*` rooms + `resyncSocketRoomsForUser` + stop putting `staff` into `studentProgressConsultancy` / `activityConsultancy`).
   - Update `RealtimeContext.tsx` to handle `staff:access-updated` -> refetch user + summary + invalidate Apollo & TanStack caches.
4. **Frontend UI**:
   - Build `/dashboard/departments` (list + create/edit modal/form, visible only to Super Admin in `SideBar.tsx`).
   - Enhance `/dashboard/users/[type]/Form.tsx` with the Super-Admin-only **Department & Scope Assignment** tab.

### Phase 3: Strict 3-Layer Data Isolation Across Dashboard & Modules
1. **Create `crown-backend/src/services/departmentScope.js`** implementing `buildDataScopeFilter(user, modelName, options)`.
2. **Add `department` Field & Indexes** to `Student`, `Task`, `Remark`, `Class`, `StudentClass`, `StudentStatus`, `UniversityStatus`, `Document`, `Incom`, `Expenses`, `Commission`, `Invoice`, `Activity`, `Notification`.
3. **Patch All Leakage Resolvers**:
   - `dashboard.queries.js` (`getDashboard`)
   - `student.access.js` & `lead.access.js` & `task.access.js` & `notification.access.js`
   - `student.queries.js` (`getPaginatedStudents`, `getProgressTrackerStudents`, `getStudentsById`, `getStudentDetailsById`)
   - `lead.queries.js` & `lead.query-builder.js` (`buildPaginatedLeadsFilter`, `buildLeadsTrackerFilter`, `getLeadFollowUpDashboardData`)
   - `finance.queries.js` & `class.queries.js` & `activity.queries.js` & `search.queries.js`
4. **Frontend Isolation**:
   - Add Department Switcher + Scope Indicator on `/dashboard` (`dashboard/page.tsx`) & list pages (`leads`, `abroad_student`, `progress_tracker`, `task`).
   - Conditionally hide `Fees Deposited`, `Total Universities` / `SubAgents`, `Recent Activities`, and `/dashboard/reports` when unauthorized.
   - Add `department` + `team_member` cascading selectors on Lead / Student / Task forms.

### Phase 4: Target Setting & Student-Wise Achievement Engine
1. **Create `Target` Model** (`crown-backend/models/consultancy/Target.js`) and extend `ApplicationMilestone.js` + `application-milestone.service.js` to capture all 9 pipeline milestones with `department` & `creditedUser`.
2. **Hook Milestones** into `lead-conversion.service.js`, `student-status.mutations.js`, and `university-status.mutations.js` (offers, tuition, CAS, visa, enroll).
3. **Build `target.service.js`, `target.queries.js`, `target.mutations.js`** with live pace calculation and `getTargetStudentBreakdown` student-wise verification.
4. **Frontend UI**:
   - Build `/dashboard/targets` (Super Admin target planner & leaderboard; Staff personal target board).
   - Build `StudentTargetBreakdownDrawer` / page showing student-by-student milestone checkmarks & pipeline forecast.
   - Embed **"My Targets"** widget on `/dashboard`.

### Phase 5: Idempotent Production Migration & Verification Tests
1. **Migration Script (`crown-backend/scripts/migrations/YYYY-MM-departments-backfill.js`)**:
   - For each existing active `Tenant`:
     1. Upsert a default `"General Counseling"` department (`code: "GENERAL"`, `isDefault: true`, `defaultMemberDataScope: "OWN_ONLY"`).
     2. For existing `Consultancy` users with `isOwner: true` or `role: "super admin"`, set `globalDataScope: "ALL_ORG"`.
     3. For existing `staff` users with `departmentIds: []`, assign `GENERAL` department (`OWN_ONLY`) — or leave unassigned if Super Admin prefers manual assignment while fail-closed personal ownership keeps their own leads visible!
     4. Stamp `department: GENERAL._id` on legacy `Student`, `Task`, `Remark`, `Class` records where `department` is `null` (preserving `team_member` / `created_by`!).
     5. Backfill historical `ApplicationMilestone` events for existing `convertedAt`, `offer.status`, `visa.status`, `enroll.status` records so existing students show up accurately in target breakdowns.
2. **Automated Test Matrix (`crown-backend/tests/department-isolation-and-targets.test.mjs`)**:
   - Keep `visibility-scope-matrix.test.mjs` 100% green.
   - Add dedicated tests verifying:
     1. Non-Super-Admin (Staff, Admin, Branch `Super Admin`, Sub-Agent) gets `403 ForbiddenError` on `createOrUpdateDepartment` and cannot spoof `role: "super admin"` or `departmentAssignments`.
     2. Multi-department counselor sees union of their own records in Dept A + Dept B, **zero** records from Dept C, **zero** colleague records in `OWN_ONLY` depts, and **zero** company totals on `getDashboard`.
     3. Department Head (`DEPARTMENT_ALL` in Dept A, `OWN_ONLY` in Dept B) sees all of Dept A, only own in Dept B, and **zero** of Dept C.
     4. Spoofing `departmentId` in `getDashboard` or `getPaginatedLeads` returns empty/403 (fail-closed).
     5. Socket.IO `student:changed` & `activity:created` never deliver Dept A events to Dept B staff sockets.
     6. `staff:access-updated` increments `accessVersion`, invalidates `leadCacheInstance`, and updates socket rooms immediately.
     7. Target achievement deduplicates multiple milestone toggles on the same student and reconciles 1:1 with `getTargetStudentBreakdown`.
