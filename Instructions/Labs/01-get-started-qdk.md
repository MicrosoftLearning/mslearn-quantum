---
lab:
    title: 'Set up the QDK and run a quantum program'
    description: 'In this exercise, you install Visual Studio Code and the Microsoft Quantum Development Kit (QDK) extension. Then use it to run a one-qubit Q# program.'
    duration: 30  # duration in minutes
    level: 200 # 100 basic concepts, 200 foundations, 300 practical usage, 400 advanced scenarios, 500 expert design
    islab: true # Set to true for catalog discovery; set to false to exclude from catalog discovery.
    status: 'in-development' # in-development or released
    targetDate: '2026-12-31' # Set to the future date when you expect an in-development lab to be released, or a released lab to be updated
    primarytopics:
        - 'Microsoft Quantum'
---
# Set up the QDK and run a quantum program

In this exercise, you'll install Visual Studio Code and the Microsoft Quantum Development Kit (QDK) extension. Then run a one-qubit Q# program locally, compare measurement results, and inspect the circuit.

This exercise takes approximately **30 minutes**, including time for software downloads, installation, or permission requests.

## Prerequisites

To complete the desktop setup, you need:

- A Windows, macOS, or Linux computer with internet access.
- Permission to install Visual Studio Code and its QDK extension.
- A location where you can create and save your own files.

You don't need programming experience, Python, an Azure account, or a subscription. The QDK displays results in a terminal, but you don't enter terminal commands.

## Install the editor and QDK extension

The extension supports Q# and OpenQASM and includes the local simulator. If you already have these tools, confirm that the extension is enabled.

1. Download [Visual Studio Code](https://code.visualstudio.com/download){:target="_blank"} from `https://code.visualstudio.com/download` for your operating system and complete its installation.
2. Open Visual Studio Code.
3. Select **View** > **Extensions**.
4. Enter `@id:quantum.qsharp-lang-vscode` in the extension search box.
5. Select **Microsoft Quantum Development Kit (QDK)** from **Microsoft**, then select **Install**. The [Marketplace entry](https://marketplace.visualstudio.com/items?itemName=quantum.qsharp-lang-vscode){:target="_blank"} identifies the same extension.
6. Confirm that its page offers **Uninstall**, indicating that installation is complete. If the extension is disabled, select **Enable**. Follow any reload prompt.

> [!NOTE]
> The [QDK installation guide](https://learn.microsoft.com/azure/quantum/install-overview-qdk#install-the-qdk-extension){:target="_blank"} at `https://learn.microsoft.com/azure/quantum/install-overview-qdk#install-the-qdk-extension` also covers Python and Azure workflows. Only the VS Code extension is needed here.

This exercise uses the **ideal, no-noise simulator model**. If you previously configured simulated noise, open VS Code Settings and check **Q# > Simulation: Pauli Noise**. Set the X, Y, and Z error probabilities to zero for this exercise. Record your previous settings if you want to restore them afterward. See [Run quantum simulations in VS Code](https://learn.microsoft.com/azure/quantum/install-overview-qdk#install-the-qdk-extension/azure/quantum/qdk-simulator-vscode){:target="_blank"} at `https://learn.microsoft.com/azure/quantum/install-overview-qdk#install-the-qdk-extension/azure/quantum/qdk-simulator-vscode` for noise configuration.

## Create the sample program

Use a dedicated folder to keep the experiment separate from other work. If you already have this exercise's `Main.qs`, reuse it only after saving any changes you want to keep.

1. Create an empty folder named `quantum-first-program` in a location you control. Choose a different name if that folder already contains unrelated work.
2. In VS Code, select **File** > **Open Folder** and open your exercise folder.
3. Review any Workspace Trust prompt. Trust only the exercise folder you created and recognize. Leave any option to trust its parent folder unselected.
4. Select **File** > **New Text File** and save it as `Main.qs` inside the exercise folder.
5. Paste this complete program into `Main.qs`:

    ```qsharp
    operation Main() : Result {
        use q = Qubit();
        H(q);
        let result = M(q);
        Reset(q);
        return result;
    }
    ```

    The program prepares a qubit, applies `H`, measures it, resets it, and returns the saved measurement outcome. No project file or target configuration is needed.

6. Select **File** > **Save**.

**Check your progress:** The status bar identifies the language as Q#, and **Run** and **Circuit** appear above `Main`. These action links use the editor's CodeLens feature.

## Run the program and compare results

Each complete run prepares a fresh qubit.

1. Select **Run** above `Main`.
2. Read the result in the terminal that the QDK opens. It displays `Zero` or `One`. Both are valid outcomes.
3. Record the result. If the completed terminal prompts you to press a key to close it, follow that prompt. Otherwise, return to the source editor.
4. Repeat until you have 10 results, recording each one before starting another run. Count the `Zero` and `One` outcomes.

Each run is a **shot** that prepares and measures a fresh state. You aren't measuring the same unchanged qubit again. The model predicts equal probabilities, but 10 shots don't guarantee a five-to-five split. You might even get the same result in all 10 shots.

**Check your progress:** The number of `Zero` outcomes plus the number of `One` outcomes equals 10. Every result is one of these two values. Resetting the qubit doesn't overwrite the saved outcome, so `One` remains a valid returned result.

> [!NOTE]
> These are pseudorandom samples generated by classical software, not measurements from physical quantum hardware. Don't use this sample for cryptographic randomness.

## Inspect the circuit

A circuit shows which operations the program applies and in what order. It doesn't show the results you recorded.

1. Return to `Main.qs` and select **Circuit** above `Main`.
2. In the **QDK Circuit** window, follow the qubit line from left to right. Locate `H`, the measurement, and the reset.
3. Select a circuit element to highlight its source code. Compare the order with the instructions in `Main.qs`.

**Check your progress:** The circuit represents one qubit, with `H` before measurement and reset afterward. The double line leaving the measurement carries its classical result, not a second qubit. Compare it with the circuit image in **Connect quantum code to a circuit**. Operation grouping can affect the appearance of the reset.

See [Visualize quantum circuits with the QDK](https://learn.microsoft.com/azure/quantum/how-to-visualize-circuits){:target="_blank"} at `https://learn.microsoft.com/azure/quantum/how-to-visualize-circuits` for details about the view.

## Explore a second Hadamard operation

Two consecutive `H` gates return this qubit to state 0 in the ideal, no-noise model if you don't measure between them. Try this optional change:

1. Add a second `H(q);` immediately after the first. The complete program now reads:

    ```qsharp
    operation Main() : Result {
        use q = Qubit();
        H(q);
        H(q);
        let result = M(q);
        Reset(q);
        return result;
    }
    ```

2. Save the file and select **Run** a few times. Record each result and follow any completed-terminal close prompt before returning to the source.
3. Remove the added `H(q);` to restore the original program, then save it.

**Check your progress:** The two-`H` version returns `Zero` in the ideal model. The restored one-`H` program can return either value.

## Troubleshoot common issues

Use these checks if the editor or results differ from the descriptions.

| Issue | Possible cause | Action |
| --- | --- | --- |
| **Run** or **Circuit** is missing | Wrong file type, disabled extension, or hidden CodeLens links | Confirm the filename is `Main.qs`, not `Main.qs.txt`, and the QDK extension is enabled. Check that CodeLens is enabled (`editor.codeLens`). |
| The editor reports a code error | The pasted program differs from the sample | Compare the complete program, including capitalization and punctuation, then save it. |
| The two-`H` version returns `One` | An unsaved edit, different operation order, or configured simulated noise | Confirm the two `H(q);` lines are consecutive before measurement, save, and check that **Q# > Simulation: Pauli Noise** has zero X, Y, and Z error probabilities. Run again. |

## Summary

You can now run the sample, interpret its measurement results, and find the operations in its circuit.

## Clean up

You can keep the sample, editor, and extension for further learning. This exercise doesn't create any Azure resources. To remove the exercise files:

1. Save a copy of any work you want to retain.
2. Select **File** > **Close Folder** in VS Code.
3. Use your file manager to delete only the exercise's `Main.qs` file. Remove the exercise folder only if you created it for this exercise and it is now empty.

If you changed existing simulator noise settings for this exercise, restore them when you return to your previous experiments.

