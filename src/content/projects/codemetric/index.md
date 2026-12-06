---
title: "CodeMetric"
description: 'A Gemini-powered Chrome extension that analyzes your LeetCode solutions and helps you do better than just "Accepted".'
date: "Apr 2025"
demoURL: ""
repoURL: "https://github.com/Karan-Manikani/CodeMetric"
---

![Astro Nano](/code-metric-banner.png)

CodeMetric is a Chrome extension that analyzes the time and space complexity of your LeetCode submissions using Google's Gemini model and suggests ways to make them more efficient.

Getting an "Accepted" on LeetCode is great, but that doesn't necessarily mean your solution is efficient. That's where CodeMetric comes in.

It provides text-based suggestions without writing or modifying your code. The idea is to help you figure out the solution yourself, not do the LeetCode grind for you.

## Features

- ✅ Automatic analysis of LeetCode submissions
- ✅ Time and space complexity analysis
- ✅ Suggestions for algorithmic improvements
- ✅ Powered by Google's Gemini models
- ✅ Configurable model selection
- ✅ Integrated directly into LeetCode
- ✅ No generated code or spoilers

Think of it as a second pair of eyes on your solution, except it doesn't judge you for using three nested loops.

## Example Suggestion

Let's take a look at <a href="https://leetcode.com/problems/linked-list-cycle/description/">141. Linked List Cycle</a>, a classic problem where there is more than one way to get the job done.

### Submitted Code

```python
class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
        seen = set()
        current = head

        while current:
            if current in seen:
                return True

            seen.add(current)
            current = current.next

        return False
```

The solution works, and LeetCode accepts it. However, there's still room for improvement.

CodeMetric identifies the following complexities:

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(n)` (because of the set)

It then suggests using a two-pointer approach to bring the space complexity down to `O(1)`, while maintaining the same time complexity.

No solution code, just a nudge in the right direction.

<!-- ![Astro Nano](/codemetric.png) -->
<img src="/codemetric.png" alt="Alt text" width="400" style="margin-left: 0;">

<!-- <img src="/codemetric.png" /> -->

## Installation & Setup

CodeMetric uses Gemini through Google AI Studio, so there's a little setup involved. Nothing that should take longer than a LeetCode medium.

### 1. Clone the Repository

```bash
git clone https://github.com/Karan-Manikani/CodeMetric.git
cd CodeMetric
```

### 2. Set Up Environment Variables

Create a `.env` file in the root directory and add your Gemini API key along with the model you'd like to use.

You can get an API key from <a href="https://aistudio.google.com/">Google AI Studio</a>.

```env
VITE_MODEL_API_KEY=<your model key>
VITE_MODEL_NAME=<your model name>
```

For example:

```env
VITE_MODEL_API_KEY=your_api_key_here
VITE_MODEL_NAME=gemini-2.0-flash
```

Make sure the selected model is available to your API key.

Keep your API key out of version control. Also, since Vite embeds these environment variables into the extension build, don't distribute a build containing your personal API key.

### 3. Build the Extension

Install the dependencies and build the project:

```bash
npm install
npm run build
```

This generates a `/dist` folder containing the packaged Chrome extension.

### 4. Load the Chrome Extension

1. Open Chrome and navigate to `chrome://extensions/`.
2. Enable Developer Mode using the toggle in the top-right corner.
3. Click **Load unpacked**.
4. Select the `/dist` folder from the project root.

## You're All Set

Head over to LeetCode, solve a problem, and submit your solution. CodeMetric will analyze your code and suggest improvements where possible (PS: possibly also roast you).

The extension won't solve problems for you, but it might save you from celebrating an `O(n²)` solution a little too early.

## Why CodeMetric?

It's easy to move on to the next problem as soon as you see that green "Accepted" label. But understanding why a solution works, how efficient it is, and whether there's a better approach is arguably the more important part of practicing LeetCode.

CodeMetric was built to make that process a little easier without taking away the problem-solving experience.

The goal isn't just to solve more problems. It's to get better at solving them.
