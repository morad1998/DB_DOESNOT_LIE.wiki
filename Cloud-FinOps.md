Source in the repository: [`docs/finops/README.md`](https://github.com/morad1998/DB_DOESNOT_LIE/blob/main/docs/finops/README.md)

# Cloud FinOps for a short-lived lab database

The experiment needed a database for about a day. The cost risk of a lab like this is rarely the price of a day; it
is the database that nobody remembers to terminate. The lab used four cost-control principles, each backed by a
script that ran.

> **[EDITORIAL PLACEHOLDER - COST: no cost figure is published yet. The final charge is pending billing
> verification; this section will state it only after that verification.]**

## Principles

1. **A deadline before creation.** A planned end at T0 + 72 hours and a hard termination deadline at T0 + 96
   hours, where T0 is the creation time, were fixed in the scripts before the database was created.
2. **Reminders that do not depend on memory.** Right after creation, five Windows Task Scheduler reminders were
   registered, at T0 + 24, 48, 72, 90 and 95 hours, each a message box, plus a calendar file with the same times and
   the deadline.
3. **A scripted, read-only cost check against a pre-set ceiling,** prompted daily by the reminders, with a
   conservative upper bound rather than the latest reported amount.
4. **Termination as a guarded command,** not a console click and not a tag: exactly one database must match, and the
   result is followed until the service reports it TERMINATED.

The `delete-after` tag on the database was informative only. A tag terminates nothing.

## Reminders: Windows Task Scheduler and a PowerShell message box

The provider that registered the reminders, as it ran (HISTORICALLY VERIFIED: it registered the lab's five reminders;
the first one fired as scheduled, and the others were disabled after the database had been terminated):

```powershell
$global:RunnerReminderProvider = {
    param($Definitions)
    $out = New-Object System.Collections.Generic.List[object]
    foreach ($d in @($Definitions)) {
        try {
            if (Get-ScheduledTask -TaskName $d.Name -ErrorAction SilentlyContinue) { $out.Add([pscustomobject]@{ Name = $d.Name; Registered = $true; Detail = 'already present (not overwritten)' }); continue }
            $action = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument $d.Argument
            $trigger = New-ScheduledTaskTrigger -Once -At $d.LocalTime
            $principal = New-ScheduledTaskPrincipal -UserId ([System.Security.Principal.WindowsIdentity]::GetCurrent().Name) -LogonType Interactive -RunLevel Limited
            $settings = New-ScheduledTaskSettingsSet -StartWhenAvailable -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries
            [void](Register-ScheduledTask -TaskName $d.Name -Action $action -Trigger $trigger -Principal $principal -Settings $settings -Description $d.Description)
            $out.Add([pscustomobject]@{ Name = $d.Name; Registered = $true; Detail = 'registered' })
        }
        catch { $out.Add([pscustomobject]@{ Name = $d.Name; Registered = $false; Detail = ('not registered: ' + $_.Exception.GetType().Name) }) }
    }
    return $out.ToArray()
}
```

The reminder definitions (as they ran, except for the text changes listed below):

```powershell
$p = $global:RunnerPinned
$deadline = $T0Utc.AddHours($p.DeadlineHours)
# [...]
$items = @(
    @('R1', 24, 'Daily cost check 1 of 3'),
    @('R2', 48, 'Daily cost check 2 of 3'),
    @('R3', 72, 'Planned end of the 72-hour window: cost check 3 of 3, then terminate when the work is done'),
    @('R4', 90, 'FINAL WARNING: terminate within 6 hours'),
    @('R5', 95, 'LAST CALL: terminate now; the 96-hour deadline is in 1 hour')
)
$defs = foreach ($it in $items) {
    $utc = $T0Utc.AddHours([int]$it[1])
    $msg = ('Lab database reminder {0} (T0+{1}h): {2}. Termination deadline (T0+96h): {3} local time. Cost check and termination are run by hand.' -f $it[0], $it[1], $it[2], $deadline.ToLocalTime().ToString('yyyy-MM-dd HH:mm'))
    $arg = '-NoProfile -WindowStyle Hidden -Command "Add-Type -AssemblyName PresentationFramework; [void][System.Windows.MessageBox]::Show(''' + $msg.Replace("'", '') + ''', ''Lab database reminder'', ''OK'', ''Warning'')"'
    [pscustomobject]@{ Id = $it[0]; Name = ('LAB-REMINDER-' + $it[0] + '-T0plus' + $it[1] + 'h-' + $T0Utc.ToString('yyyyMMddHHmm')); Utc = $utc; LocalTime = $utc.ToLocalTime(); Label = $it[2]; Message = $msg; Argument = $arg; Description = ('Lab database reminder ' + $it[0]) }
}
$reg = @(& $global:RunnerReminderProvider $defs)
```

Changes for publication, in all excerpts on this page: the message text, the message-box title, the task-name prefix
and the task description were replaced by neutral text (the originals named the lab project and its database); in the
cost check and the polling loop, two call labels were renamed (`usage_summary`, `state_poll`) and a project prefix was
removed from four helper names (`Get-Prop`, `New-Dir`, `Get-Stamp`, `Write-DurableFile`), and one comment line was
omitted; `# [...]` marks omitted lines; every excerpt is dedented by four spaces. The logic is otherwise unchanged.

Notes:

- The task runs `powershell.exe` with `-WindowStyle Hidden`, so only the message box appears. The message is built
  without single quotes because it is embedded in a single-quoted PowerShell string.
- The task runs as the logged-on user (`-LogonType Interactive -RunLevel Limited`); `-StartWhenAvailable` makes a
  reminder that was missed while the computer was off run at the next opportunity.
- An existing task with the same name is never overwritten.
- The message box in the lab used the four-argument form of `System.Windows.MessageBox.Show` shown above. It did not
  set an owner window or a TopMost option; a variant that forces the box on top of other windows was not part of the
  verified scripts and is not shown here.
- The reminders only display a message. They never run the cost check or the termination; a person does.

## Cost check: Usage API with a conservative upper bound

The check, as it ran (HISTORICALLY VERIFIED: it ran several times while the database existed; after termination the
same command reported that no lab database existed), with the compartment name replaced by a placeholder:

```powershell
$p = $global:RunnerPinned
# [...]
$t0 = [DateTime]::Parse($facts.time_created_utc).ToUniversalTime()
$hours = ([DateTime]::UtcNow - $t0).TotalHours
New-Dir $global:RunnerInputDir
$filter = Join-Path $global:RunnerInputDir ('usage_filter_' + (Get-Stamp) + '.json')
[void](Write-DurableFile -Path $filter -Text '{"operator":"AND","dimensions":[{"key":"compartmentName","value":"<compartment-name>"}]}')
$u = Invoke-OciRO -Name 'usage_summary' -OciArgs @('usage-api', 'usage-summary', 'request-summarized-usages', '--tenant-id', (Get-CfgValue 'tenancy'), '--time-usage-started', $t0.Date.ToString('yyyy-MM-ddT00:00:00Z'), '--time-usage-ended', [DateTime]::UtcNow.Date.AddDays(1).ToString('yyyy-MM-ddT00:00:00Z'), '--granularity', 'DAILY', '--filter', ('file://' + $filter), '--query', 'data.items[].{a:"computed-amount",c:currency}')
$items = @(@($u.Data) | ForEach-Object { $_ } | Where-Object { $null -ne $_ })
$reported = 0.0; $currencyOk = $true
foreach ($it in $items) { $a = Get-Prop $it 'a'; if ($null -ne $a) { $reported += [double]$a }; if ((Get-Prop $it 'c') -and (Get-Prop $it 'c') -ne 'EUR') { $currencyOk = $false } }
$estimated = [math]::Ceiling([math]::Max($hours, 0)) * $p.PriceDevEur + [math]::Max($hours, 0) * ($p.BackupBoundGb * $p.PriceBackupEur / 730)
$basis = [math]::Max($reported, $estimated)
# [...]
$worstUsd = $basis * $p.FxRateCost * $p.TaxBound * $p.FxMargin
$status = 'OK'; $code = 0
if ($worstUsd -ge $p.WarnUsd -or $hours -ge $p.PlanHours) { $status = 'WARN'; $code = 5 }
if ($worstUsd -ge $p.CriticalUsd -or $hours -ge ($p.DeadlineHours - 6)) { $status = 'CRITICAL: terminate now'; $code = 6 }
if ($worstUsd -ge $p.CeilingUsd -or $hours -ge $p.DeadlineHours) { $status = 'CEILING OR DEADLINE REACHED: terminate immediately'; $code = 6 }
if ($u.ExitCode -ne 0 -or -not $currencyOk) { $status = $status + ' (Usage API not usable; estimate only)'; if ($code -eq 0) { $code = 5 } }
```

How to read it:

- **Reported** is the sum of the daily `computed-amount` values the Usage API returns for the lab compartment since
  T0. **Estimated** is the list price per started hour plus a bound for backup storage. The check uses the larger of
  the two, so a delayed or incomplete usage report cannot make the result look better than it is.
- The basis is converted to US dollars and multiplied by an upper bound for tax and a currency margin, so the
  worst-case figure is compared with the ceiling, not the pre-tax amount.
- Thresholds: WARN at **[EDITORIAL PLACEHOLDER: amount]** or at the 72-hour plan end; CRITICAL at
  **[EDITORIAL PLACEHOLDER: amount]** or 6 hours before the deadline; CEILING at
  **[EDITORIAL PLACEHOLDER: amount]** or at the deadline. Exit codes 5 (WARN) and 6 (CRITICAL or CEILING) make the
  result usable from a scheduler or another script.
- If the Usage API cannot be used, the result is marked "estimate only" and the exit code is at least 5 (WARN).

An OCI Budgets alert rule is a documented, complementary control; it is not part of the verified material in this
repository.

## Controlled termination

The termination ran once, on 2026-12-13, after the experiment and before the deadline. Its order:

1. read-only checks of the operating environment and of the lab compartment;
2. an identity check of every database found there (region, exact display name, database name, compartment, project
   tags, tier, workload type, creation time); exactly one must pass, any other database is left untouched and
   reported;
3. the candidate must be the one recorded when the database was created (a local creation ledger); otherwise nothing
   is sent, unless the operator re-runs with an explicit acknowledgement after recording why the ledger does not bind
   it (not needed in the lab);
4. one delete request, `oci db autonomous-database delete --autonomous-database-id <database-id> --region <region> --force`,
   plus the `--config-file` and `--profile` options of the local OCI CLI configuration;
5. read-only polling until the service reports TERMINATED.

The polling loop, as it ran (HISTORICALLY VERIFIED):

```powershell
$state = 'UNKNOWN'; $deadline = [DateTime]::UtcNow.AddMinutes($global:RunnerPinned.PollTimeoutMinutes)
do {
    $g = Invoke-OciRO -Name 'state_poll' -OciArgs @('db', 'autonomous-database', 'get', '--autonomous-database-id', $target.Id, '--region', 'eu-frankfurt-1')
    $state = [string](Get-Prop (Get-Prop $g.Data 'data') 'lifecycle-state'); if (-not $state) { $state = 'UNKNOWN' }
    if ($state -eq 'TERMINATED') { break }
    Start-Sleep -Seconds $global:RunnerPinned.PollIntervalSeconds
} while ([DateTime]::UtcNow -lt $deadline)
```

Observed: one delete request; three polls returned TERMINATING, the fourth TERMINATED; an independent read-only
check afterwards listed the compartment's only database as TERMINATED. Billing after termination is not claimed
here; it is part of the pending billing verification. A database already TERMINATING would not have received a
second delete request.

## Reproduction cost

**[EDITORIAL PLACEHOLDER - COST: the cost of the lab run and an estimate for reproducing it will be added only after
the final billing verification.]** To estimate it for your own reproduction, use the current price list of your
region and service, your own run time, and the same rule as above: take the larger of the reported and the
estimated amount, and include tax.

Prices, tiers and billing rules change, and they differ by region and account. Check the current Oracle pricing and
billing documentation before you create anything.
