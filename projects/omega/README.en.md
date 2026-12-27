# Omega · Tracking technical incidents

[Portfolio](https://github.com/MedByteSystems/MedByteSystems/blob/main/README.en.md) · [Français](README.md) · [Offline demo](demo.html)

At 8:15 a.m., a reception terminal loses connectivity. An employee reports the problem and a colleague takes over the desk an hour later. What has already been checked? Has anyone accepted the ticket? Is the terminal ready to use again?

Those answers can easily get lost across emails and attachments. During my internship at **Omega Ingenieros**, I worked on a Laravel application that keeps the initial report, technical assessment and resolution tied to one incident reference.

> The internship application remains private. The screenshots and interactive example below come from a separate simulation with fictional data. The simulation illustrates the workflow without connecting to company systems.

## Try the example

Open [demo.html](demo.html), select **Download raw file** on GitHub and open the saved file in a browser. The interface is in French. Change the priority, acknowledge the report, describe the repair and confirm that the terminal works. Use **Imprimer le bilan** to print the summary or save it as a PDF. **Réinitialiser** starts over.

The example runs in memory without an account or network access. You can jump between stages to explore them. Server permissions and the company database are outside this simulation.

## 1. Report the symptoms

The terminal has power and the neighboring workstation is online. Capturing those observations gives the next technician a starting point.

![Fictional terminal incident and priority](etape-1.png)

## 2. Acknowledge the request

The technical team reviews urgency and records its initial assessment. The reporting site can distinguish a submitted request from an acknowledged one.

![Priority and acknowledgement](etape-2.png)

## 3. Document the proposed action

The technician records warranty coverage and a plan to inspect the network connection. Someone joining the case can see what remains to be tested.

![Warranty and intervention plan](etape-3.png)

## 4. Verify recovery

The team replaces a connector. The site then completes a test session. The final report distinguishes the repair from the evidence that it worked.

![Service confirmation and closure](etape-4.png)

## Engineering choices in the original application

| Need | Implementation |
| --- | --- |
| Keep one case across teams | Laravel and Eloquent associate the incident with the site and reporter. |
| Separate responsibilities | Role-specific routes and Blade forms support site staff, technicians and administrators. |
| Find a case | Reference search and filters by status, site or period depend on the workspace. |
| Communicate progress | Status updates trigger database and email notifications. |
| Review operations | The dashboard groups incidents by period and status. Dompdf generates case files and reports. |

**Stack** · PHP, Laravel 10, MySQL, Blade, Tailwind CSS, Alpine.js, Vite and Dompdf.

The example demonstrates the handoff between users. Measuring business impact would require comparable acknowledgement times, resolution times and reopening rates. No internal figures are published.
