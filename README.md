# e-Yantra Robotics Competition 2026-27 — StrataCobot (SC)

Ubuntu 24.04 · ROS 2 Jazzy · Gazebo Harmonic

The task pages are the full instructions. This page is the short version.

## 1. Install and build

From this directory, with ROS 2 Jazzy already installed:

```bash
./requirements.sh
cd ..
colcon build
source install/setup.bash
```

## 2. Start the world

Task 4B has one launch file. Leave it running in its own terminal.

```bash
ros2 launch eyantra_kepler_colony task4b.launch.py   # Task 4B
```

Wait for `Task 4B world ready` before going on. For an evaluation, start the evaluator first
(step 4). Task 4A runs on the remote hardware; its page says how.

## 3. Your scripts

Your code goes in the **`algorithms`** package, under these names:

| Subtask | Folder | Scripts |
|---|---|---|
| 4B | `algorithms/scripts/task4b/` | `task4B_perception.py`, `task4B_manipulation.py`, `task4B_planning.py`, `task4B_navigation.py` |

For each script: make it executable (`chmod +x`), add its path to `SCRIPTS` in
`algorithms/setup.py` (e.g. `'scripts/task4b/task4B_perception.py'`), then rebuild and run it:

```bash
colcon build --packages-select algorithms
source install/setup.bash
ros2 run algorithms task4B_perception.py
```

Rebuild and re-source after every edit: `ros2 run` starts the installed copy.

A launch file of your own that starts all four also works. Put it in `algorithms/launch/`, which
`setup.py` installs, or in a package of your own. It starts your nodes only: launch the world on
its own, as in step 2.

## 4. Evaluate and submit

Run the evaluator from this directory, in a terminal where the workspace is sourced
(`source ../install/setup.bash`). It starts **before** the world.

Task 4B is two runs in one evaluation:

1. `./eyrc-sc-evaluator --task 4B --team-id <YOUR_TEAM_ID>`. It waits for the world.
2. In another terminal, start the world as in step 2.
3. When the evaluator prints `Ready`, start your four scripts.
4. Press `x` to end the first run; a run that earns the bonus ends on its own. Stop the scripts
   and the world, launch the world again within 3 minutes, and start the same scripts at
   `Ready`.
5. Press `q` to end the second run. The evaluator writes `result.zip`. Do not unpack or edit it.
6. Zip `result.zip` with your four scripts, any other node you ran (named
   `task4B_<what_it_does>.py`), and your launch file if you used one (named
   `task4B_nodes.launch.py`), and upload it, named as the submission page says.

---

The UR7e description in `ur_description` is modified by e-Yantra from the upstream
Universal Robots ROS 2 description; see `ur_description/LICENSE`.
