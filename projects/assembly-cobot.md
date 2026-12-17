# Assembly-Cobot — Vision-Free F/T Force-Controlled Solar Assembly

**Team project (4 people) · Doosan Robotics ROKEY AI Bootcamp · Aug 2026**
📂 Code: [mi1nn/assembly-cobot](https://github.com/mi1nn/assembly-cobot) · 🇰🇷 [한국어](assembly-cobot.ko.md) · ← [Profile](../README.en.md)

<p align="center">
  <img src="https://github.com/mi1nn/assembly-cobot/raw/main/img/01_post.gif" width="49%" alt="Column insertion">
  <img src="https://github.com/mi1nn/assembly-cobot/raw/main/img/03_snapfit.gif" width="49%" alt="Snap pin fastening">
</p>

## 1. 30-Second Summary

| Item | Details |
|---|---|
| **Results** | Built a **vision-free 4-stage solar structure assembly** (columns → frames → snap pins → panel) on a Doosan M0609 using F/T force control for outdoor dust/lighting conditions, backed by a ROS 2 Action–PostgreSQL pipeline logging every step 1:1. |
| **My Role** | **Project manager**, layered system architecture & 3-level execution model design, force-control refinement, and DB-driven Action interface. |
| **Process** | Locked scope via 10 requirement docs → decoupled robot control from DB via a ROS 2 bridge → replaced hard-coded part lists with DB-fed Action goals and added force-control retry logic. |

## 2. Key Problems Solved & Process

1. **Absorbing part tolerances and insertion jamming without vision**
   - **Process**: Straight insertion jammed under part tolerances. Built **two-step insertion** (initial insert → second seating press) with a **25-point retry search on a 0.3 mm grid** on first-insert failure, **XY periodic vibration** to seat frames and align panels, and **quadratic arc paths** to clear fixtures between low pickup and high install positions.
2. **Tight coupling between robot control and web/DB state tracking**
   - **Process**: Split the stack into `Web dashboard → Flask → PostgreSQL → ROS 2 bridge → robot control node` so the robot never writes to the DB directly. Modeled execution in 3 levels (`work order → work execution → operation execution`) mapped 1:1 to ROS 2 Action Goals/Feedback, and moved component specs out of hard-coded scripts into DB-backed Action parameters.

<details>
<summary><strong>Full Details: PM Docs (10 Specs), Force-Control Summary, Tech</strong></summary>

### Project Management & Documentation
- Managed project scope, test plans, and the final scenario across **10 requirement documents** (business, system, function, interface, test, hardware, DB, ops, maintenance, final system scenario).

### Force-Control Mechanics
- **Two-step insertion**: First insertion followed by a second press to seat the part; on failure, searches 25 points on a 0.3 mm grid and retries.
- **Periodic fitting**: Small XY vibration seats frames onto columns and aligns the panel.
- **Arc paths**: Quadratic trajectories transport parts from low pickup points to high install points without contact.

### Tech
ROS 2 Jazzy · Doosan M0609 · DRL (Doosan Robot Language) · F/T force control · Flask · SQLAlchemy · PostgreSQL

</details>
