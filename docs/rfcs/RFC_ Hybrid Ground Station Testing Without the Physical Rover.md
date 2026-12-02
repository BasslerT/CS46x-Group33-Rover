# RFC: A Hybrid Testing Approach for the Mars Rover Ground Station Final Draft

Author: Vivek Bhagavatula  
Date: November 22, 2026  
Status: Accepted

# Problem and Context

The Mars Rover Ground Station team is developing a Unity interface that exchanges information with ROS 2 systems. The Rover-Unity README describes Unity controls, readouts, and a communication interface that uses structured data over UDP. Developers need to check whether their interface changes work and, when necessary, whether commands and messages work with rover-related equipment.

Several teammates work remotely. Traveling to test communication creates scheduling problems and interrupts rapid development. At the same time, not every Ground Station feature needs rover hardware: teammates can reasonably test Unity interface improvements from home, while some ROS 2 message exchanges and sensors may be tested separately.

The decision is which tests can run remotely. A component that works on a desk may behave differently when integrated. Full-system communication and realistic 3D visualization may depend on inputs or interactions that an isolated setup cannot reproduce.

If the team makes no change, Unity-only development can still happen remotely, but developers may have to travel to test the rover-dependent portions. Delayed integration testing can allow problems to remain undiscovered until an in-person meeting. The team has not yet completed physical-rover verification of the current Unity–ROS 2 system, so a remote-only result cannot currently be compared with a full-system test.

For readers unfamiliar with the tools, Unity is the application engine that displays the operator interface, ROS 2 (Robot Operating System 2\) is the framework used by rover software to exchange messages, and UDP (User Datagram Protocol) is a lightweight network transport used by the existing interface. A successful Unity build only shows that the code passed compilation; it does not establish that a button sends the correct ROS 2 command or that telemetry reaches its display. The decision is hard to reverse after multiple teammates build features around an assumed testing workflow. A poorly chosen model might produce false confidence, and a damaged loaned component could be expensive or unavailable for the next team. We can change the workflow later, but doing so after dependent features have been declared ready would require retesting them.

Since the October draft, I have compiled the Unity project and interacted with some of its buttons and controls. Interface errors remain, and communication with ROS 2 has not been verified. Separately, I have observed ROS 2 nodes and topics running. These are observations of separate subsystems, not evidence of a completed end-to-end integration; the team's Sprint 2 technical notes document the Unity troubleshooting and visible ROS 2 nodes and topics \[3\]. The team also launched Gazebo and arm-related simulation software, but has not yet made those simulations function as intended. No physical-rover verification has been completed as of this revision. These limitations are the main reason a documented sequence of remote and on-site checks is needed.

# Options

## Option A: Full rover simulation

Build or adopt a virtual rover that produces representative ROS 2 messages and responds to Unity commands. Developers could test much of the Ground Station remotely with repeatable inputs, including unusual conditions that may be hard to create with the real rover. The main cost is engineering time: simulation behavior, sensor models, message definitions, and dependencies must be implemented and maintained. A simulation that differs from the rover could provide misleading confidence. It fits a team with time to maintain realistic models.

Option A1: Small message-level mock rover. Rather than simulate the complete rover, a lightweight program could publish a few expected ROS 2 topics and accept representative commands. For example, it could send a known position or status value, then verify that the Unity display responds. This would test the application contract with far less modeling effort. Its weakness is realism: a fake reply proves that the software handles a particular message, not that the actual arm, motor, or sensor will behave as expected. This option is best for early bridge development and repeatable regressions, and should complement rather than replace physical checks.

## Option B: Independent component testing at home

Allow developers to borrow approved individual components or sensors and test them away from the rover. They could verify a component's messages, basic behavior, and compatibility with their Unity or ROS 2 code without scheduling a full rover session. This appears simpler than developing a complete virtual rover. However, equipment may be unavailable, fragile, expensive, or difficult to transport. Power, timing, physical mounting, and communication conditions may also differ from the installed system. This fits safely removable, relatively independent components.

## Option C: Scheduled physical-rover testing

Keep development and interface work remote, but reserve predictable in-person sessions for changes that need the assembled rover. A teammate on site could carry out a documented test while a remote developer observes the results or joins a call. This avoids building an entire simulator and gives direct evidence from real hardware. Its costs are travel, limited access windows, coordination work, and delays if a teammate cannot attend. It suits final integration, not minor changes.

## Option D: Do nothing

Keep the current informal division between remote coding and whatever physical testing the team can arrange. The immediate cost is minimal and it may suffice when few changes need hardware. Longer term, verification timing and responsibility remain unclear. Remote contributors may wait until the next available rover session before learning that their assumptions were wrong.

The new team agreement makes doing nothing less attractive than it was in October: developers now expect changes on a GitHub branch to be tested before merging into main. This is a team process requirement as described in our discussion, not a claim that GitHub automatically enforces a branch protection rule. Option D would leave both the type of test and the responsible tester unspecified, even when a merge decision depends on them.

# Analysis

Performance and security also matter. The testing process should not add permanent overhead to the operational Ground Station: remote test tools should be separate from deployment code when possible. Tests involving motion commands need approved procedures and a safe physical environment. Loaned equipment must be secured and returned. From a maintenance perspective, a small collection of documented component tests and scheduled integration checks may be easier to change than a large simulation infrastructure. These are expectations, not measured results.

The most concrete example is the Unity-to-ROS 2 user interface. A developer may be able to compile the interface and click a button at home while ROS 2 independently lists active topics. Nevertheless, those two successes do not prove that the button changes the intended rover state. A minimal mock can confirm that a test message reaches the expected software handler. A component model can then check higher-level behavior, and an assembled-rover trial is needed for physical consequences. The increasing fidelity also brings increasing time and resource costs. The team's current evidence ends at compilation, partial interaction, observed ROS 2 activity, and launching (not successfully operating) simulation tools; claims beyond that would be premature.

Gazebo's published ROS 2 integration documentation explains how simulation and ROS 2 can exchange messages through a bridge \[2\]. This supports the feasibility of connecting simulation and ROS 2, but not the correctness of this rover's existing Gazebo setup. Before relying on a simulated arm, the team must establish which model, controllers, message definitions, and launch settings match its current ROS 2 installation. The README and relevant scripts in the Rover-Unity repository \[1\] should be checked against observed software behavior rather than assumed correct from a successful launch.

An important objection from peer review is test duplication. Comparing every home test against a full rover test would nearly double work and create a bottleneck. Instead, repeat only integration-critical behaviors on hardware: command paths that could cause movement, sensor values used by operators, changes to network or message contracts, and representative milestone demonstrations. Purely visual UI adjustments can receive local interaction checks without an immediate rover booking. When an integration-critical change fails, fix it and repeat the failed checks before progressing. This tiered approach protects scarce access time while still detecting the mismatch that remote-only tests could miss.

# Recommendation and Verification Plan

I recommend combining Options B and C while keeping Unity-only testing available remotely. The team should approve home testing only for components that can be tested independently without introducing important environmental differences. Components tied closely to the assembled rover should remain on site. The team should set recurring integration-testing opportunities and designate an available on-site tester when a remote developer cannot attend. The intention is to improve convenience without giving up real-rover verification.

The main verification method comes from comparing environments. A developer should first complete an approved remote test, then repeat the relevant behavior during an in-person rover session. If the component works remotely but fails or behaves substantially differently when installed, the team should investigate why. Repeated mismatches would be grounds to remove that component from the approved remote-testing list. This is more useful than assuming the approach works simply because developers can test at home.

Proposed acceptance criteria are: each approved component has a repeatable documented remote test; its corresponding physical integration check is completed before the feature is treated as rover-ready; mismatches are logged and reviewed; and the team can identify which features are still awaiting hardware verification. The team can compare travel needs and verification delays against a measured baseline.

The implementation order follows current priorities rather than assuming the bridge already works. First, fix Unity display, button, and other interface errors and document a repeatable local interaction check. Second, demonstrate one known ROS 2 message moving from the bridge into a Unity readout and one safe UI command reaching the expected ROS 2 receiver, using recorded values or a mock rather than motion hardware. Third, make an existing Gazebo or component model respond correctly, or record why it cannot yet be used. Fourth, use approved portable hardware where simulation is inadequate. Finally, carry out supervised full-rover checks before calling the integrated feature ready. Each stage is a prerequisite for claims about the next, not a claim that these milestones have already been achieved.

For each integration-critical pull request, the developer should record the branch and commit, what was changed, the exact test steps, expected values, observed output, and whether physical testing is required. I am available in Corvallis to act as the on-site tester when hardware access is arranged. Remote teammates can push their branch and provide reproducible instructions; after the appropriate checks pass, the team can merge it to main. The agreement to test before merging must be distinguished from automated enforcement in GitHub, which I have not verified. A failed or incomplete check means the feature remains unverified and should not be merged under the team's stated rule.

To make 'repeated mismatches' measurable, I propose a pilot of five paired remote and rover trials for each approved hardware-dependent test case. If two or more trials produce different pass/fail outcomes or materially different values outside the case's documented tolerance, pause approval for that remote method and investigate the model, setup, or device. One serious safety-related mismatch should stop testing immediately regardless of the count. Five trials and the two-mismatch trigger are proposed review thresholds, not measured reliability statistics; the team should confirm them before use. Record the baseline time from test-ready to verified, number of on-site visits, failure reports, and number of tests deferred for hardware so the team can determine whether the hybrid approach saves effort.

# Constraints

The main practical constraints are equipment availability and teammate schedules. Shared components may already be needed by another rover subteam, and an on-site tester may not always be free. Borrowing should require permission, tracking, and clear responsibility for safe handling. The team must also check relevant hardware and software licenses and project ownership rules before distributing devices, firmware, or third-party tools. No specific partner confidentiality permission has been verified here. Public documentation can support the RFC, but private telemetry, credentials, unreleased partner information, or sensitive designs should not be shared with external AI tools without authorization. 

A loaned component must be inventoried, approved by its owner, and accompanied by power and handling instructions. Nothing that could move unexpectedly should be energized without an agreed safe test setup. Simulation configurations should not quietly be substituted for operational rover settings. Network credentials and partner-only configuration should stay outside public test fixtures, and no external model should receive private rover files without authorization. These constraints rule out unapproved component loans and sharing private project data with outside testing services.

# Delegation and Validation

The ideas behind this RFC, including the problem, testing options, and hybrid recommendation, came from my own understanding of the Mars Rover Ground Station project and discussions with my team. I used AI to draft and organize the sections based on my own ideas, project details, and observations that I provided in the prompts. I did not ask AI to invent project evidence, and I am responsible for reviewing the final arguments and conclusions.

For this revision, I provided AI with my Unity compilation and interface observations, ROS 2 topic inspection, simulation status, team workflow, and reviewer feedback. AI drafted explanations and revision-log entries from those inputs. I personally checked that Unity compiled but still had interface issues and inspected the running ROS 2 nodes and topics; the Sprint 2 technical notes record those checks \[3\]. I have not verified an end-to-end Unity–ROS 2 exchange, a physical-rover test, or enforced GitHub settings. Before considering a feature rover-ready, I will check its expected message and UI behavior, obtain team approval for any motion test, and compare the result on the assembled rover. An incorrect control command or misleading simulation is the highest-cost risk. The mock-rover option and two-of-five mismatch threshold are proposals, not test results.

# Decision

Accepted: the Ground Station team agreed to a hybrid testing approach. Developers will continue Unity-only work remotely, use existing simulation tools where practical, test approved independent components when appropriate, and reserve assembled-rover checks for integration-critical work. This decision sets the testing direction, but it does not mean that the process is fully implemented or that Unity–ROS 2 communication and physical integration have passed. The team will revisit the approach after the first supervised remote-versus-rover comparisons.

References  
\[1\] OSU Robotics Club, Rover-Unity repository and README, [https\://github.com/OSURoboticsClub/Rover-Unity](https://github.com/OSURoboticsClub/Rover-Unity)  (project architecture and UI/bridge context; implementation details require code verification).  
\[2\] Gazebo, ROS 2 Integration, https\://gazebosim.org/docs/harmonic/ros2\_integration/    
\[3\] BasslerT, “Technical Notes: Unity Ground Station and ROS 2,” Rover-Unity, Sprint 2, https\://github.com/BasslerT/Rover-Unity/blob/main/docs/Rover\_Unity\_Technical\_Notes.md      
Revision Log 

| Source | Feedback | Decision | Where or why |
| :---- | :---- | :---- | :---- |
| Peer reviewer 1 — Michael Mcallister | Explain Unity, ROS 2, and UDP | Changed | Problem and Context: definitions and compilation versus communication |
| Peer reviewer 1 — Michael Mcallister | Explain why the choice is hard to undo | Changed | Problem and Context: false confidence, equipment risks, retesting |
| Peer reviewer 1 — Michael Mcallister | Add a lightweight fake rover option | Changed | Options: added Option A1, message-level mock |
| Peer reviewer 1 — Michael Mcallister | Define repeated mismatches | Changed | Verification: proposed two mismatches in five trials; safety stop |
| Peer reviewer 1 — Michael Mcallister | Support analysis with project evidence | Changed | Analysis: Unity UI, ROS 2 topics, simulation status |
| Peer reviewer 1 — Michael Mcallister | Double-testing could make verification inefficient | Changed | Analysis/Verification: repeat only integration-critical tests on hardware |
| Peer reviewer 2 — Zachary Goldstein | Reference broader team documentation | Changed | Analysis/References: Rover-Unity README and Sprint 2 technical notes |

