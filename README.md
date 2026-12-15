<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>LAMINOIR SH-ARRET — Rolling Mill Maintenance Management System</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-app: #f1f5f9;
      --bg-card: #ffffff;
      --border-soft: #e2e8f0;
      --text-main: #0f172a;
      --text-muted: #475569;
      --accent: #0284c7;
    }

    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background-color: var(--bg-app);
      color: var(--text-main);
      margin: 0;
      padding: 0;
      overflow-x: hidden;
    }

    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }

    /* Compact table for PLANNING DES TRAVAUX DE LA MAINTENANCE DU LAMINOIR SH-ARRET */
    .planning-tight-box {
      padding: 0;
      margin: 0;
      gap: 0;
    }

    table.sh-planning-table {
      width: 100%;
      border-collapse: collapse;
      border-spacing: 0;
      margin: 0;
      padding: 0;
      font-size: 10.5px;
      line-height: 1.12;
      table-layout: auto;
    }

    table.sh-planning-table th,
    table.sh-planning-table td {
      padding: 2px 4px;
      margin: 0;
      border: 1px solid #cbd5e1;
      vertical-align: middle;
      word-break: break-word;
    }

    table.sh-planning-table thead th {
      background-color: #0f172a;
      color: #ffffff;
      font-weight: 700;
      font-size: 9px;
      letter-spacing: 0.01em;
      text-transform: uppercase;
      padding: 3px 4px;
      position: sticky;
      top: 0;
      z-index: 10;
    }

    table.sh-planning-table th.day-col-hdr {
      min-width: 68px;
      max-width: 82px;
      text-align: center;
      line-height: 1.15;
      white-space: pre-line;
      font-size: 8.5px;
      padding: 2px 2px;
      background-color: #1e293b;
    }

    table.sh-planning-table td.day-span-cell {
      padding: 2px 1px;
      text-align: center;
      min-width: 68px;
      max-width: 82px;
      vertical-align: middle;
    }

    .day-box-badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 16px;
      height: 12px;
      border-radius: 3px;
      font-weight: 800;
      font-size: 7.5px;
      line-height: 1;
      border: 1px solid transparent;
    }

    .day-box-active {
      background-color: #dbeafe;
      color: #1e3a8a;
      border-color: #60a5fa;
    }

    .day-box-done {
      background-color: #d1fae5;
      color: #065f46;
      border-color: #34d399;
    }

    .day-box-blocked {
      background-color: #fef3c7;
      color: #92400e;
      border-color: #fbbf24;
    }

    .day-box-hold {
      background-color: #ede9fe;
      color: #5b21b6;
      border-color: #a78bfa;
    }

    table.sh-planning-table tbody tr:nth-child(even) {
      background-color: #f8fafc;
    }

    table.sh-planning-table tbody tr:hover {
      background-color: #eff6ff;
    }

    table.sh-planning-table tbody tr.zone-row td {
      background: #e0f2fe;
      color: #0c4a6e;
      font-weight: 800;
      text-transform: uppercase;
      padding: 3px 5px;
    }

    .team-select {
      font: inherit;
      background: #ffffff;
      border: 1px solid #cbd5e1;
      border-radius: 4px;
      max-width: 122px;
      padding: 1px 3px;
      font-size: 10px;
    }

    @media print {
      * { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
      .team-select { appearance: none; border: 0; color: #000; }
      tr.zone-row { break-after: avoid; }
      .no-print { display: none !important; }
      body { background: #ffffff !important; }
      table.sh-planning-table th,
      table.sh-planning-table td {
        padding: 1.5px 2.5px;
        font-size: 9px;
      }
    }

    .job-subtitle-list {
      margin: 1px 0 0 0;
      padding: 0 0 0 11px;
      list-style-type: disc;
    }

    .job-subtitle-list li {
      margin: 0;
      padding: 0;
      line-height: 1.15;
      font-size: 10.5px;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">
  <!-- Toast Banner Container -->
  <div id="toast-root" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none no-print"></div>

  <!-- Main Application Mount -->
  <div id="app-root" class="flex-1 flex flex-col"></div>

  <!-- Modal Root -->
  <div id="modal-backdrop" class="fixed inset-0 z-40 hidden items-center justify-center bg-slate-900/60 p-3 sm:p-5 overflow-y-auto no-print"></div>

  <script>
    /**
     * =========================================================================
     * LAMINOIR SH-ARRET — ROLLING MILL MAINTENANCE MANAGEMENT SYSTEM
     * Standalone single-file HTML web application.
     *
     * Key features & updates:
     * 1. In Settings and role/account labels, "Supervisor" / "Superviseur" is
     *    displayed as "Director" while keeping compatibility with stored roles.
     * 2. In the SH-ARRET ROLLING MILL MAINTENANCE WORK SCHEDULE table:
     *    - Start and end dates are split across each day across the schedule
     *      span, with vertical two-line headers showing day name on line 1
     *      and DD-MM-YYYY date on line 2 (e.g., "Samedi\n28-11-2026" in FR).
     *    - For each job row, cell background color fills from the job's start
     *      date through its finish date across those day columns.
     *    - Column widths are cleanly adjusted and extra spacing removed.
     * 3. In "+ New Work Order", the Zone field defaults to blank ("") while
     *    still supporting selection from suggested zones or custom typing.
     * 4. IndexedDB persistence, BroadcastChannel sync, JSON backup/restore,
     *    FR/EN language toggle, Admin history deletion, 12 reports, and work
     *    execution workflows are preserved.
     * =========================================================================
     */

    const LOGO_SRC = 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAScAAABKCAYAAAD5R5JxAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAAFxEAABcRAcom8z8AADUbSURBVHhe7X0HlBTVtvZb71/v/9+693rVa86o5BxngIFhGBgyEoecQXLOCAICopIURCUoUZCMoAiCgOScc5aMxJ7O+fv3d6qK6ZnpGRgYoIH+1to0UydVd1V9tfc+++zzXwgjjDDCCEGEySmMMMIISYTJKYwwwghJhMkpjDDCCEmEySmMMMIISTx15OS9dAp+yw39rzDCCCNU8dSRk23SADjmjwY8bv1IGGGEEYoIeXKyWCw4f/48Ll68mG65cOECrly5DKfTofryXTsDa5s4JNTIBu9fh9SxQFhlLLa5EKSvYHLhgvZ569ZN+P1+vZcwwggjIxDy5PTTTz+hSJEiiIuLS7eUiolBk0b1sGfXdtWXc9F4JMS9BVPkf+BcPF6OeNVxwufzYtGCn1CmTBmUDdJXMClbVvv8avQXcLszVhMj2bndLkWsmjjVOQYDxw6s5/UGr5de+Hw+2O122Gw2JRn9HR9riObtdzmUIJXrcl/weuC320Ss8Dts6u+nDSFPThMnTsRLL72EbNmyKcmePTty5MiRphh1M737LsrGlsTWbVsB+9+w9q4lxPQ8Ekq8CkvT4vBdvaCPopHT9KkTkSVLFmTJmjXNsXic5VmysF5WDOzfG26XS+8pY3Dz+lVM+GYsunbpiO5dO6Nfnx7Yu2eXXpoIktiUyRPQo1tndOvSCf369sS6NSv10vvD0aNH0KJ5U8THx6NixYpYuHChXvJ0w5dwGY7ZX8A6tClsn7WEa9NC+L0ZSdzyYtq+HJaW5WBpFA1Ltxpw7Vqhlz09CHlymvXjj8iVIxty586tCIHkUKBAARQqVCio5M+f/zZ5vP/++6hdoyoOnDkDbFiIhHJvCzG9hoSYN5EQ/SqcS7+7fVP5/T4snD8buXPlRFYhJ/aRM2dOFCxYMEn//JvHWZ41Kwks2wMhpwvn/kKr5g3lfHIhX948iCxcECt+W6aXJoLn3bF9a6mTG3ny5EaxokUw7fvv9NL7w65dO1GoYH689957eOGFFzB+PLXNMNw7V8DcsABM0S8hobS86D5tAp/5ql6aEfDDtWo6TEWehSnX/8BU/m0418zUy54ehDw5/SXE8svSJfh58WIsWLAAEyd8i0oVyyNfvnxJSIPCY7Vr1cQcMQVZd/78+Vj351rcPHcEjgENYYp4Tm6mtzQp+RosbUrDd+tvfSTgnBCCMQ61hNGjRiK6RPHbZMjP2JhojP96nCrX6i3A7l07lAmUkeC5tGjaQIiQpJMXhQsWwG/LftVLE0Fyatf2Q+TJnQe5RCIjiuCHid/opfeHnTt3oED+vMiUKROef/55fP3113rJ0w3HzNGigT+rNPCE4q8goWpWeM+k9GHeO4ScVk6DqdC/YMr5f2Aq9wYcq2foZU8PQp6cksPv86B9uzbIJRpOIDFRY+KD+d34sXrNRHhXzVRvH6U1GeRU6g35fEPeUKm/kaxmEzp3bIccoilxDBLFR316ipbk1Gs8OJxXmlMjRUzquxUpjOWpaE4d2rdBfiHmvCLFi0Vi6uSM0ZwuX76E7ydPUqQ0atQo7NixQy95euG3XIdtcAuYCj6j3UfUwou9CNfyaWLvZZRp54f39D44fxgB54RP4Zw9Fp4z+/WypwePHTkRI78YLuZVgSTmXZ48eRBXtgw2rlut19KgbqZBjZEQqDUZEi3aU5cK8Jmu6LVTYsqU75E5c2Y1Bs29RYsW6CUPFqFATmGkhGfPGpjr50dClGhMBjnJfWQdXB9+m0mvFUZG4LEkp59+nIaSJaKSmHa5hZwqlC+HPbu26rUIUY/XzoWpauakWtNtcnodCbFvifaUuso8d+5c5bviGHSWr1y1Si95sMgocrJaLTh+9AgOHz6EgwcP4ObNG7h+7Sr27d0rZttO7Nq1C8ek3GY16y0S4bDbcfLEMRw5chiHpO3169fU8UuXLuLggf04In1SbDJGIDi5cFnqcEwK69zQ2xq4IefAPngOlL1yPqdPnYSTM1PJQJOZ/fEcDh06iIsXzuHa1SvqvHn+O6T9/v37cOnieb2FBpfLoers2b379jh79uzBUfk+HD/98MH501cwFXteIyVD5D4y18oN3/njer3U4XeaVRiL98A2eHdvhnffVnhPHYDfel2vocFvvaVMRe/pA/CdO5oq8fkt1+A9sQfevVvg3SP9Hd4J78UT8Hu18JkkkHvFd/0CvCf3ieyH79o56fcGvGePyHno7Y/tVnVCAY8lOc2eORUloooHJafdO7fotXiBr8E2VFTwIkG0Joq6sV6FtXsV+FK5+HPmzElCTr///rte8mCRUeS0e9dONKxXG9WqVkalCuUwbuxojPz8U5QuFa2c+5GRkagTX0N+0ymwWJIS1LGjh9GscT3VtkxsNObPm6OOfz95gvRVFtU/qKxk7erf5TwS47zMCSZ8OuRjaVcJVatURKMG8fhTn0H0ej04dfKYnMMwuV5xKFy4MArKb1squiRaNWuMhfNmpTgPkt8348agYvmyqFq5Ivr06oYRwwejXnwtREREqO9Rtkxp9OvdHVeuXFJtzGKSL144T+rURFTx4ur6sR5favE1q2GUjH/k0AEhsLs30f3mK7AOaRZwP9E1IPcQXQQxb8C1+kdFAKnBf/MSnD9/DUvXckionFXavQlzuXdhaR0Nx+xhQion4deDgz27lsPSIRaWVsVh7Vsd7r3JZmD9XvguHodj2mCYm0Ygoczb6n4mSVo+jodrzayUhOaxwTlnJMzNI2H5sARsY9rDMfczWOT+T4jLpJ1Pg4KwftURvhsX9UaPDo8lOc2aMeWuyMm9fQUSashNEExrMqSklFXKDNfGeXqrpHjcyWnjhnUoVjQCefPmUf0ULVpUPdCc/cwlkjdvXvkd8yK6ZAnMmDY5Ccns3bsbpUpGqTqZMr2DSZMmqeOzZ05D0YjCqg+WDRncX7SsRI3n3NmzKFc2VpVlzZYN9erUwrEjB1TZ/j070bxpIyGKQup8OfPJGdjcubXz43l8981XisQMmBNuYuCAvsqsZh3GvUVGRqjvzHOgSZ8zZy75npFCSHNgt1nx1ZgRKFasKApIfdbJroeB8P88lj9/AbRu2Qznz57RR7kz3AfWIaFRQTHpXtW0pcaRSKieU7uH6CL4pCH8DqteOyl818/CNrItEsoLCQiRJZQQs7DYS/L5spCCaPBl34Glfzy8os0QrrWzRasX4iv6AhJq5YRz/Vx13ID39G5Ye9dUmj9fsKZiL6j4vYQo6Y/9V80O+8xhMnDi7+h3mWEf213NAibEyJgkpPLvaeMXl3Nh2+IvCnHK87BGiFYsj0eJJ5acqDXZR3VUFy0oKRkib4uEkq/A1ideGqV86z3u5LRh/Xp5SCNVGTWHPEIYfJjpr6PwGD9JEvG1aiiTz8DevXsQHV1Ctc2U6d3b5HTowF7Uqlkd2bPnUGWVK1VM0m7zxnWqz3z58iNz5iwY0L+/Cii1WRMwfOgnyCVj5da/F8c3zoH1OflAjWrtqsS4nkRyyq7qsh1/l3zyyXb8m0TYQjSvK5cvYf/eXSgpJEfCMr5joUKJ47AuQ02+GD4shUmaFpxLvpd7RR5e0VAYL+ecMw62gU3kHpNjJV+FOT6faEcpzUWaWM65o2EqJaRGAigpZEBCIIlQ6+Ksn5CQuXdV0c408861RsiJmn2k3L81hJzWaVor4fdY4fiur3YuxaU/uidYl6L6E7IUojLXyQ/3lp/1VtKO5PSVkFNhISfWI6myPT/5N/uR72HpWxO+qxpJPko8seTk2fUHzJXkrcALH4yUAkUuSEKVbHBtWqTaBuLx15zWi1lTVPWh/U55UblieQwdPEBpDoULFZYHtqBqW0y0qhW/LdVbauQUU6qkastYp8mTJ6vjnK3s1bOHivUiQVCT2bF18+2y8WNHqWuTN28+RBQphJnTpqiyLZs2oHxcGSGn3MgvJBEbUwpjvxyJJT8vRPcuHeRctHAQEmWPbl1VG4LkNOjjfooM+R14vlHFi6Fd6xZoULeW/Ea50bVzexw/dlTV/2rMF0oTI9kVFQ2rT89uSoP8fcUyDBrQR0zakujSqYOKJbtb+K03YB/ZQTPpot+AqcI78B7YDOfCcaL1CClQExLtx71+vtRO+pLznT8qpltJmCL4ohTzixpTjRxCAh8oMyyBfbYoDve+dVKZ0eb0lf4kWpFeV+oEak7u/etgblhI06pILPXywTFzONxr5sH6WUtNmxKC4ovZ/klzvZVOTmN7yHk8r9338j0SqmcTU7WhmHaVYCr5MqwD68MbIjODTxg5xWG3mA1wWmD7uodcdHlDJCeiYMI3DrWnAfXlyid1yD5J5MTfq1LFcvh50XxcvngOhw/uR9sPWyptgg9yREQRfPv1aL1l6uREzJj2gwr4zCMEVEA0kq9GfS5H/bCYzagrZhzbkEzqyP9Pnzim2nw/eSKyZ8uqxisiv+ePM2dIfc0vcubUCTRr3FDKNO2pcqVKOHVCI5vk5JQ7V258OWYMjhw+gD27d2D+vLk4dlSLM+ISnn69u6kxckk9xsTt2LJelRE3rv2NzZs24tTJE/qRu4Pn6HaYGwkhRL0iD/3LsHStAN+1v8TUWy0aU145JiQimpDt85ZSOWlArnv9zzBF09yS+0zMJ1vnqnBvXALvqV3yuVQ0/A5wbQh8MaZNTgwtMBUTQqMGVv4d0ejEHBfiIbyXT8LSs5rShGjmWRoVg++y5qhPQk48FzEpHVOGw3vuEDzHdsD560wVwhAqeKLIqWKFCth/RG7SYzvlgubS3irByCiYyE1nrp4L7h2/6aNoeJLIKVu27Ph06CB4xMQyMHfWdKWFUNMgOY0VrcNAWuR05vTx26Ydyxs1qAeP14MTx48iQrQValQ5c+RAv769VX36gQYN7K/CMlifPqndO7Yq4rl+9TJuiTk0bHB/FC6sXctSYk7+vPAn1daScOs2OfGax8XGqJm+YOA4H/XprsiJv12Z2NIYM2oEfvt1KbZsXI998vKy2xL02ncP16q5MEX9Rz3Upohn4Zg8UEjIoWbLrJ2qKC1FmUQNI+AzJQb2UotyLhwvGpcQAs0mRnsv+14v0+C7cZb/an8opE5OfrddyKwbTAX+pe5vc5PC8JzYLsfN8Nmuwe+8BdsPYvLRQa40tFxwbTTaBpCTWBTmBgWEIEM3fuqJIScGZdaIr4url87CNfFjTVUORkKpibK5X4V1aDN5wyT6IZ4kcnr//czyfbQH3sDmDWtRtkwscubKpcjp669G6iVpkxNB046/O304XDB99q8z6trQt0PfVtHIIpg+RWtz49pldO/aUQgmuyKOskIavXt2xfBhgzFETMxPBvVH00YNhJyKKHOQ5zxzmtY2kJxIXI0b1MGJY0dUWXJwGdHYMSOU1kTzj2PRAR5XJkbN3LHtQOlryeJFQoh3l9fLb5eH+uvet026hApvw7058SXmmNAfplg5ztinuHfhVu4BzZnsd5hgGy+EQIcz/TtNiijHetpIg5xs12Eb2lI/l9dhrlsAthHtYJdzsH/TR6QXrD0/0MiJ51M1G5zLNV9hEnKi9tezKryX7hz+8KjwxJBTjhw5Ub9ZM+D4Tlhqix2fHq3JELlg5pp54d6dSECPkpxaNmt4m5yKCnGsWJ5UqyNITh07JCWnKZO+1UuTk9P7aslNILZv3YCyZcvcEznNmDpZzZBR64qKisLMqd+jTavmipx4PWqKZnX4oGYm3Lz+N3p276zIib8l++TaxPfknEiaFGp2dGJzhq9woQJCbBNV2+TkRD/TMWrIqWDX9q0qIJezeyQpTgBwZpLnSSKlT4vLciZN+Ea0qJRxVclB7YIairqnOFPXPBKu7b/Cd/2cmHZn4Vg4WpGAFpgppt2ID/WWog9dPw9L/9pamRCNuVVJuI8mzigHRxrkZL8B26cfauTEcjknU6F/w5T/H6JN/VOTws/CVPQF7Xg5Mft+m6C1TU5OXSvCeyE4yYcCnhxyyp1X3ozV4Zn9GSwl5YJG8U0lkh6S4lux1Kuwje4kKrsW//JIyal5IjkVKVQQK1Ys10uTokP7tgHkVBTTf9AeaiI5OXG9YSC2bVl/z+S0f+9OVKlcSREKwxMa1Y9H6RgtforT9j26d9driuakyKmTIieWc5qfGlv5cnEoF1dWCf/PSQ0eZ/zU4gUpzbq7ISc65WdM+x516sQrs45mK0m0oGhRJCc64/lZQo7v2nmnJTl+uNcvlftJM+no5zHXLwjL8GawftUB1i/bw/JJAy1uSc12vQJLi1IqiJLwmS7DMrRxIjm1LCHkpE0epI60yEk0p2GtNHLi+VTMDHPt/DDXKQRzfEFN+P+6RWCulQ/mFtFw6TN9YXJ6CAhGTjnz5EPdynFwTR0Ae/cqsDQqCnOl7GoGRc3G8cYJRkjJRQjN3KAIPPu1ZTCPipyuXL6Izh3bqLc9H2ZmS5g3N3E62QCn6Js3baIeNppSjBP6dUmidvQgyYmR2506tJdzzKV+H872ccaN9SPEDJ34beJCYY2cNM2J163GB1Uw96fpWLt6BVYuX6rkj99/xZpVv2GV/mnMpgU6xO+GnDT4cePGNSyYN0sFbA77ZADatW6pyI9hBTT3csi5zJ87W7TP1ON5GNFt/05MOk7p8/4gIfCTZtNtkXssRr9/GFJQJTvcWzQHt99thX1SP41kxKwzNywI976kS6xSIg1yctwUzam1Rk70G7WLgXPNDLj3roJ7x6+a7FoO957f5fM3ZQX4RcNTbQMd4mFyejAIqjmJql4vPh5+01X4b1yG7+Ipsf0Xw/Z5C3mrZRFyEg2KfiXj5kpNOMsR/Qrs43qqsebMnfdIyMnltGPsl6PUw8yxqZ107dwBly7QeZqIFct+RmxMjPotSGTUPg7sS8z79CDJiZg8YbyarudsH0m0kEgu6atqlco4opt0hM2SgAEf9bkdSEmnNvNT+X1eZZpSSLTXrl1Rmo92XCONeyEntqVznBHgjGWyWsy4eeMG5s2ZrTJN8Hz5m37z9RgZL8hSDx3eC8dhbhutiEDdH7x/+KLj3wwfUCL/Z9ySfv8kxIppN84IhRCiWTBWC5BkuzKvw7mAqWcMQvTDZ7sl3zdw0XDq5MRYPMdYIctCz2haXKOC8J6g9hdAsH4PfNZr8vZgnzyulYXJ6SEguM8pB+rVr6/XMCAX6epZuLcug3VQfbkx5MYxbrK0pOiLMDeLAi4ewNxFSx4JORG/ixmXM2cO9dDzTc+o6H69e2DDn6tw9NBe/DRrGmrWqCZlWjBiXnlwW7ZoBqfDrvfw4MnpyMG9oo2UV74d/kaalpcL7du2gTcgTzvX202aOEEFP7IOpW+vHkK2icF+WzetFxO1HWZOn6of0ZBecmI4wadDB6Nbl87Ytyep2TZjOh32WuBmDiGnSUKugeeZHJ7Ny2CKkRebIqU3YK6WXUyzSJibitlkSLMI9am0dJJT1EuwtIwVMtCug2fLCmlPApMyzug1iFDxUZ5TW+GcPxrWTlXh/JUzeEZGzTTISeBiKEFRPZAy9i3YRraH72bichPPoXWwDWgofSa9XmFyeghIlZzq1dNrpARjOezThojK/b5cGC3KNygxURhkV+IlUZtGY+7iRXhfz0rwsMnp6t+X0aZ1K2TJmk2tQaNjl+ZS3fhaaN6siZBCWTHltGhvmnVFpM6iBYk3MfGgyYlhCW3btJLxaX5qJh39O98HySm1Rcgnrkxp5ZxWZCvfpU3rD/HRRx8pqVunthBQNqkTi8UL5sGhk2x6yOnatb8x/NOh8lsUVOfUsEE99OnTW/Xfr19fVKv2gTpHZdblyI6VKxmJHqB1BMDvssEx9RMtSlvuF1PxF2Af2VVM/g3w7F2XKPvWq09LkyhNk4oS8+2DXHDvX6P68V35C5bO5YVQ5L6T+8sk5GWunVeOVYK5Vi6YCv8L5nqF5CW6hKOqNmmRk2f/nzDXL6D1R22s4ruw9qoH+9COSixt46Td89JnfjhXTIffq/lPw+T0EHAv5ET4bDfgWvaD2P2F5eJoN1wKYqLI24gXEF0qY+awHngvh6YVPGxyIv5cvUrF/HAGiw+UeuPnyKlmtgx/FJ3mXBLSr09PJJg0R6yBB01OxKQJ47S1bvkZ+JhLTMtyOH7koF6aCHPCLXwxfCiyy3ehf4z1aeaxbwq/F49zyUsPMWGNRbnpIae9oinlFm3T+L3Yht9bG+N9+c00YmS8VcvmTdUGGKnBd+2CmHQxou3os3Q1ssO9LeWMqQH7ePn9GVLA5SOxb6q/FbwuIYmpuCUmHbVy5Z+KegUq9omOchJfwX8LqcTcXnCbFjkxPMExeYCQpbRXy09eF4L7N0wFOGMnQhNSyIekZ/msqZCSFhoTJqeHgHslJwOuP2bD3KCQNpvHtXXBCEpUZlTNjBlVCyNbAW3l/KMgJ5vFjPlzZqGeaBV0imeRBzebPHB86LQ85lkU+Qzo1wfHj6YkhLVrVgtxZcc777yjsln++CMXdCZi04bVKCIazGuvvy5EkQUjPhuilyRmwmTb5557LtVMmMeEiDj79sabb+Ktt99Ck0YNkyzcDQTTt/Tq3hUMFSBp8DtwUW627Nm1AE3RdhjvtHJ5IgkkmG6gV4/OeOWVV9UYVSvFqej2YDh79rQQ2QCUKV1KfqvMivz4WxnC0IU8uXPJOTbAdn3JTXD4VBS3qcD/qmn6W1n/S8yvSmI+pb7mzL1DMwFNuf8vTDn/W7SbwrfNLZ/pKuyTP4a5Rg4hjWe06X4hCRKUqci/kSAave2LDvBd17Iq3M6EmeO/YYpLmQmTloBtRBsV1GkqqIcPqP6e0/oXIrT2rA7XpiWiOWlBt35XAmyft1XfxZTj/8D8YXHpJ+U9Eyp4KsmJcK6cAXPd/JoPKhUNylvqdayPfg8VixZCrgKPhpwM0B8zaOAAtGrZEnXr1lZLRGiydO3SBRO/G49rV4NrAIcPHUSvXj3QuXNnfPjhh9i4caNeouGYENqAAf3Rvn17dO/eDb8sSVxGcfr0KfTr20e1bdWqVZrf/bPhw9GuXTt07doVC+YmDfRMjvPnzuDL0SNlzHZoUL8u6oiZSpOuTevWGD5sCHZu26TX1GC3WTDrx+lo27YdOnTsqJINXjifOklwgTHvEf42TZs0Ur8VpV7deLRs1RKfDB6osiOkDS/cm5fC1qsRbP2awdq1DlwLEkM0gsFvugL78C5am14NYf+iK7wXEzUTzvw5fx4PW9+GsLavCEubOJGysPdrCMesz5Vmb8Czfx1sHzWHrWdD2IZ3gPvgBr0kEYwsd0wbBlufwP7iYO1WE/bvPoLnxDa9pga/xw7X0h9g7V5P+m0k2tcgFYcVqnhqyYlwLP4aCZXeT9VJbi39Jm7FvoOhJXIje8EiyPwIycnAVTFDdm7fhO1b1uHQgT3weh7fLYOYDO7gvl1CvOvUdzLdytidmDkDePrkUfmt1ouWtB67d2y+66jwBwkuQfGe3Q/PsU0iG4W0gqdZuVv4fS7pbx88RzcKIW2F/2ZoJIu7XzzV5ASvW1RpUY2ZNIwzH0EIyiNlK0tnRZxoT2+LSfWoyenJRHCHdBhPN55uchJ4Lx6DpX1ZNcUbzLyz8rPM2xgUlQuvZ8kaJqcwwnhIeOrJiXCtng1zpcxQgZrJyInijX0Ty0tnQ0SOLPhlRcZsWBlGGGGkjSeGnJieg2up0pMT2oDfdhO2Yc20KeNUtKdbIl0KCTmtXqu3CiOMMB4knhhyYmAfl0ycOqklKEsvPMwPXSOHFtQWQEwUk4g/5jUsLfY29m26U7qLMMIIIyPwWJLT9CmTwJXmgeTE4DyuK9uxLelU+V3D54Xj2z5aUFsQ7ckix85zWcuK2XqDMMII40HisSSnX35eoFJzcMlGIDlVrFAe+/Zs12ulH9z/K6FKFtxexJmcoIq9CPugRmqjzjBCE3Z74rpCIq2MA2GENh5LciIBVa5UQS1FSCSnvCon0JZNf+q10g+/5aaWIJ47ZAQhJ02jeg2udYuVpvVEw536Sv0HDj2XVlBwpb03+ELd/fv3Y/bs2bBYtOUaW7ZsURJq8HqD3zsejydDydTtDv473bp1Cw7HI7y+d4knhpyYAkMlWtOzJ94r3Jt/FRISzSmIaadEzD5Lv1ohsenggwAJ2nNoE7x6PquHB59Kd+M9uA7ek0kjmwkuwvWdPQLPnt/hD1iBb+Cvv/5CixYtULx4cZWDa9OmTahUqRKaNm2KkydPhoQGRdLcvXu32nXYICiel8lkwo4dO3DixIlUiSs9cDqdOHPmDP744w/9iAaOv337dkycOBFHj96bb/Zh4vEiJ79PyanjR1Dtg6pqkalBTlwAy80h+/fro1e+N/j+/gvmTnHazF0wcmK2zLi34N6Z9MI/9vC44T2zB47R7WGvmQvOif30gocAtwuefX/AMbgh7PULwbU0YA2fT0jr5iW4Fo2BvXEk7D2rwXtO26AzEKNHj1YLepmCt3Tp0iqshC8v/j1kyBCllTwqkHAuXbqEUaNGoWTJkvjkk0+U5kLNhiTat29flC1bFr/88ove4t7AcW7cuKG0x8qVK6NBgwaK/JgUkMT3xRdfIC4uDjVr1lRbs4c6Hhty4puT6UZ9F4+pcIH69evDSMRmCMkqvnYtnDl1H0nbxWxwzRmlrQZPTXsSs88yrCl8Cdf0Ro85mOht6bewN4+Grfw7sBb4Xzi6x+uFDx6uyYMVKdliX4etxAtwjGmvl8jlOCaE2TYOtuo5YCv6PGw1ssKzO+WLYf369WqTBZJRw4YNMX78eEVWTDUzbdo0vdajwcqVK1G7dm2l1WXKlAktW7ZU2hIXYfOcee/yXl60KHFd471g69ataNasGaKjo9UiavZ95coVpSVRiyxWrJgah7s+Pw7BxI8NObn3/AHzR1XhO6T5ENq1bSNklFNlXjTIiSk4ChYoiCGDP4bdmnS//XThwGbcommXypIW5TCvkAmevVq+nsceQk6uiT1gK/4fIYdXYIt8HvZWcfCbA7c4enBw9q8LW8Qz2tglX4aj6wd6iWgDe9fDGvuyENMLsMnvbot5GZ4/km7SQFALoTnXuHFjbNu2DTdv3lRZFD7//HPlYyEelWlH0nn77bfVy5NCzeX06dOYMmWKCh6mMC3NkiXM53TvWL2aGSaKKGLiODExMcqMo5b01ltv3U4Xw0wNs2bN0luFLh4LcvJ77bCN64FbJZ6Fd7cWKjB+7GgULlJI7Y9mkJNKyJY7j0ob++XoEWoDxfTCLKS2dNI4bIt5Vx6EVDSn0nK8+Muwj2wLvzP0HYt3hh+umZ/AFveOfOc3hKRegq1mbnh2pdyK6kHA+VkrGfdV2OR3tRV/EfbaBeG/quUP9x7ZDltt0ZpITGXeFq3uH3B/P1SIJqWzlzN1e/fu1f+C0k6uXr2qzJrFixdjw4aUK/sfBtauXavySZEYSEJMGrhmzRosW7ZMaTMkjYwgJ/qtqC2xP85k83mYMWOG8nExNQ3Hp/vj3XffxZdffhkSfri08FiQk+fIZpgbFMatnP8D169M4erFiWOHUbFCORV8aZCTQVC8ONxKafDA/mozxVMn0k6o5fd58NfpE1i+7Bd8+tlwVC5fBt+UyAF3bGrkJMJgzQ/ExJBzexLgXvE9bBXeE81FSIKJ0vrFw3syMRf5vcDvvAl/wgV5CNKO2ndOF2IUc1KNXeYtOIc0v52U33v+COwdYqVMtKro12CrJaT5+4yg5BQMCQkJytdCP9SYMWP0ow8Xu3btUqYUCYgaTa1atZSpRcLk8bslpzvNsl2+fBkVK1ZUpi37q169ujL1OBZ9XTxGcmLqn549eyryDmWEPDn5vQ7YJw2CSUwObvls/aIV/Hremwnfjlc/eGC8kyE8zrdF6VIl0Kt7J8yeNRMrVqzAn2vXYMP6dVi/bh3WytuLx6ZOmYx+vbujTEy0ssmz5i+Ij4rnAZjVMBgxUahVlXgV9nFd4Pc8PtqT7/xhMddSpg3x7FoOW6WsSnOxCem6fk+6K+3dgqThPbYDnlXz4ZryCVzf9IRr9ijReNfCb0+apdOAa/kE2Kpkga0Yx84Bz86leomc7/WzcHxcB7Yo0ebE3HQOayrX/6peemdQW6LW8vrrryuH9KPAsWPHlCnH+5Ray6RJ2iaXNK3uRE7UbhgisXDhQnX+3377raqX2mxbjRo11D1MLenjjz9Wx86ePYv4+Hg1PsmJBNmrVy9cuxbaPtOQJyfP8W2wtCih5Usu+RrMzSLhvaDtc28VE6xzpw5iylGNTYwWN4QXgheJF4U3AIWbTpaOLolSJUuoXNd58uSWi6WpwdzPjG2yFiiMNoVzwSwEZA5GTIbIm9xcIxfcR0IvliYYfKf3yINeG+7Vc8j6+lENvhO7YKucTSeIbKJJBU/JmxYYnOpZPQu2ruXERBMtJ+pl2EqIRImpVj8fXPNGSZ2Ub2v3H9Ngq6qNbSc57Qggp1sX4RjaWJGmleQ0VLQqyxW9NG2YzWaMHDlS+XRICpzRy2jQ10X/VlpgmANDGnj/kShJMMSdyIlaEh3XdPBzNQRJhVoR79XWrVsrczF50Gnz5s1VPdbv3VvbCp5hBSQttuPxyMhITJ069ZHOYN4NQpucxNxyTP0UCUX1DQTpoI55FZ7dXN+m2csnjh9R+7Zxj336m3iRgxEUjxvCv7ljSfJjrMv/Z+YGncXy40iFbLCn6ncSUefzBmxfdxPtKf0Ljh8muDOtS8wlW+F/wTG6ndrWOhAkDXuNfJrmxP38pw3WS+4OfusNuGYOg71adthKCTFFi4mmHNjy+8TIJ/8u/yY8v02Xk0lKjN4j62GvJWMXewG2iu/D9UtiKIHfbYNrYn/Yiv5H+cLsXcqrRG13gtVqVRoK7wE+lEwJzJAC+p8yChxj6dKlylykvye1vqmhUFMhsdCk4mYL1Ijmzp2bJjnRJ0UfEgmF34HtSTwGydDhzTqBJDNw4EB1L9NqoLbGcag5cbaQ7ejvYjs6z0MdIU1OnjP7YGaupaIBGxrSET2hL4yk7QQJ6qPePdSGkiQpXjgKZ+8KCOGQdJgDXH0mE0VcIkYbHitWKgaftG2I6zK2JZUsmbeFW/3UKwifnGvowge3mFa2UqLFRP4Hjp5V4Lt8Ui/T4Ldb4GgZrWk6Zd6AU8yxJPC4xP6St3SwyHinHc7JHwmxvKeRG/vgttwkJTq5uX0RPyOfg6N/PHxXT+sNNfj+Pg173SIaAUkfrsVJfUPueeNgLfKsNpvXPBKew0nT+CYHNQ4GGtL/yOvLGSzOUDEVMR3kaYGxQiQdBjKmBT703PChRIkSigArVKiQauwQfTuDBg1SGhxNrg4dOqiAyHnz5qVKTvQfMVyGZML7kt+Ddan18P88RgJi+uTz5xNT7XKGkt+XZVWqVFHa499//600LY5jkBMd8qGOkCYn57yv1XY8SeKNaErVyy+mXdKH65rcdBvWrUG3zu1QXC6ioQ3dnWgaExcTd2rfBn9u2ohrh7bB2usDbSFwIBklFzrG6UD+foCcRca9lTMant/EdBLNxVZcHvDGheA9sVsv0eB32uDoXU3TeqJegHNgU71E017cyybD+WU7MQ2TkjBTzjrH9xZSeVeZb8qpXeE92NuXhr2eaEPUnkhOFJJLowLwHkq2ONvtgr1RCY2c4t6CY0IvvUCD5/d5sBZ+RneIZxezL/UYHWovP/30k4op4sPMgMe2bdsqcqKDmDNXaYEEw+BFxkmlBYYrfPDBB0oTokZD4iHpBCM/Eh1nx0gYrEdCuX79OhYsWJCEnKiFESQ+lvHepLbD8qpVqyozkKRLpzdJhuNSI2IEvAEGYLJPkiAJkyELnBRgoCe1rrDmlAHwntczVEb8R9sixyADElXJV+D8ZQKS7pKq4exfp7FdbpzFi+ZjyKCP0LhBvNpdNqpYJEpEFbst3LGkTGwptGrRGAP798aP06dgp6jmf505pXVkuQJr/9paMGYgGQUT0a7MDSPgPXdncyO94ExiRpCe9/wB2DuVhy3iOdjq5oH3aNLNJqkZOcd2VDN11iL/hqNrbb1ARjdfhmNQfVirvJWEGGgauiZ9DFu5t6Vf0WyaFIbzu97w7tkE36n98GxeCnvbUhqpkJxIXE0KpiQngaNnDSGvl0TDeh2OEa31oxq821YJsUp79hPzCjyr5uklSUFi+vnnn1UUNGenOI3OIEQSA8mJWvEPP/yg1w4Oxkqxbps2bfQjKcEobMNMI3EYGgk1tWHDhgWdUWO/JDISBP0/dJLTWU+zjcdITjTRDJBwunTpogiNRMuYKPq3qHF99913qi/GdHHDikC/EwM+qc2RBElCf/75p2ozYMCAMDllDHxCPpNhig6evoRkYO1cDn5rWlOhfly88Bf27NqOdWvXYNXK3/HHqpW3hX//uXY1Duzfg/NnT8MtpkkgVAK6L7toe4AlHz+5lBTtScwYx8xheuuMAzUc16op8HvuLwm+z3sL9oENYM3/T9g7x8EXJAm+c85wNZVvExPK3q6S/IKaCedZPwf2+LywRv4b7kXaZpm+v0/AOaaLRkzlM8H5VRchnS1q+6FAuCb20XxJJCfGMNGkvJVyxw8Ski2GWttLcPRJGp3uk9/AVienIidr4X/Bs2S6XpIULpdLLVuhf4mfJCaCpg41CUMDIYGxbnLwWI8ePVQ9RlQzgDE5Dh06pAI7aV6ROOrUqYPu3burUAWSFbUWkuGRI0eSjMEIdp4XyYGERA2NfdH0YjuSEx32gX6rCxcuqB1tqEGRDKmV0b/Ur18/NV6wuK2DBw8q8uH3JUEvX75cmXZsY5BTqVKlUqy7C0WEJDn5rp6DpWPiDqkphI7osm/BvYVrkR5MIJnfaYJ9XI+7Iydukigmi+XDGHiv6ppXBsGzZRlsbYuLSdUL7ulf3rO4JgyEvXFRWDkj1qQoXN8OSlpn2ig4elTXyIkxRTXzwvXdQLimfA5Hhzil0bCto3UcPPMnwPl5G1hLST3217wonD8Ohmfbb/BsXALPmrnwrJ0H9+pZcA5pqs3akZzk09GpHFwzv5DxRgeMPwb2D0srrY3alb1W/oAyOfcR3WCrklk5160F/wHPz8GXo3BWiuTAh50PL00zmjT05VDToObEMq47++yzz5SJRKG5xKUkJB0u/aApxbqcYePMmlGPpEMTkcREzYSaEs2vc+fOqU+2JSmwnP6twDH69Olzmxx4biQ+EhjJkudEAuJ5cXaR9enMp5bH7bwM8qIjnTFbERERai0eyYx+L2MMyuDBg1VgJ9vwfBgqQ5IcMWKEOkbiLVeu3CMLSE0PQo6caKq5fpuKhKg0duSl8C3av47ScB4EfDfOwTqogYqtCjp+cqHvSR5sx4yM1Z68u1bDVi2zPJT/VFrDPQsdyjSLyoimw99OzLCkdZ5JJBHWiREyEvMuxXFGj4tpZSulz8bJcXvdfLA1KiTmYu5Eqad/Vs2SxClur5YN1ljpW0gmcHwt+FMfQ/oNLGMIgdGHtdA/UyUnmjR8MOksJhHwgedDPn36dLWkg4RDIUGQrIydgFmPbWjOkZjo4OYxPsysYwj7ICkZDmqS0IQJExQBEjSdSCLsg/WMMSgkLfbLsWNjY9Xs3uHDh2+TU/LzMsYjmbAd++V34t8cn3/zfI26hlCb47mxL5ITNSeCJMZz4FjU9g4cSLl4OtQQcuTEKW9r98raNs3BSMAQIQNzuUxw//FgMlN6Lx+HRUyQOzrEA0XMF0vzaDGZMm6jQkVOtbJrDy8f0PsRPvyG3Kk8sE7y4wwPCDzO/4s2q8gquSRvz7+N9oESWMeoF6Q8NXKiE5maEh9kPrzGw84HlHFC1Kj40BoExf8bwgedElgerJ4hRhnbUIuhNnP8+HEVk8TxOG5q7dIip2DjGccDy1KrawjLkpMT/VQkJ5KmkUYm1BFa5MQFqGvni9mm7R8flAAMUY7xV1WApu/qWb2DjIP37EFY2pW6M0kGCtOsVHwPjoVf6r3cP26TE7WewIc31CQ5mRgSrO59SGrkRF8NNRdDayFBUcvgA0qfkBHnYzzYGSUkKI7FaX9qJzTZ0hrnTuSUUWKQ02+/adu6M+jSIKcmTZqoFCqhjpAiJ9+ty9oMmZgRQR/+5KKyBoipMLGPPMUpHZz3A8++jUio+r5mrgUbOxUxFX0B1vYVMmxF/2NDTg9J0jLrOBVPkqBpxweUJhLje9atW3c7Zij5Q5wRYph5nFWj5hasjiEPm5yMHFGMa+LvQYIKk9M9wLN9JRLKiEakSCf4w59CGCTJJSSb7y8XTnK4/lgIU+TzwcdMS3g+5d+Fc4m2ROF+ESanpJIWOXFK/eLFi2o2jjFHJAHGPHHqn38/CBIwhBoUCcEwq1ITg5zoEGcMEsMKqM0Eq3s/kpyc6AAPk9M9wm+5BdvH9dPn46HQvBNNy9ImFp4j97jzSjIw+tw+aYAWYxVszDuI0p561lLxQfeLMDkllbTIyQBnp/jgM384iYkBj127dn0gJJBeMciJ2QKYZYD+MBJGsLr3I8nJidojHexhcko3/HBvX4aEcm+LGZUOrckQml7FXoS1T214Lx3W+7x3+C6ehLlppOZDCjbenSSK2lMmuH6dovd473gg5ETn9Z38QRnpM2I/wZzjqQkd5sGOi9wNOSUHU+R26tTprsiJmg9nxQynekZLIDlxmQyJ4m7JiW2N2btg5YGSnJxI1NTuOMNHEzecQ/xuYU2AtVc1mPL/A6bCz8JU5Ln0ScTzMBX4l8g/YRXty3P83vMj+x1mOKYPl3P53+Bj3a3k/G9Y2pZLsYYtvfDuWAVb9SwZR04MBaj0HmwVtGR6QesoEhGCYPI5428hfxVdnt7zYP3SQkxVZUwh7DsSFOOsuBSGZBak/F7IiWvbmD7kTiRARzYf6kaNGiEqKkoRQbB6qQnb03QkCQQrpwSSE4MjuVTmTudFwmQdBobSDKR5djfmYyA5Me0KgzMZbsCYK2qUoY6QICfftQuwMnq5Rw1Ye9cWoroH6R0Pa7fqsPSsBuf6OXrP6Ycv4Srsk/uovu79XES6VoN1WHN4jqa9SPVO8B7cCFt8dljz/I96MO9ZGFcU8QzsdfLA+XVX2JsVhTX//0tZT0jZFv0yHANqw96hjDZu0Wdhb1UKjl61FHGovpK3S0VsJV+AvVcNuOaMgKNNaVjzpvE9CsjYoj07P28l42QKOo7l/f+CZ176dtjhYl4GWL744osqrimYMKUKH2hGZG/evBnjxo1TDzNzfrPMqMeH2/DdkLwMkiAhMfKamQB4PLBNoDBdLjUfRoxzzR1TnDDXVGr1OT7HIzFxoTD9aQzAZDwTy4K1oXAcan/MA0WQnNgHc4xzXeDjgJAgJ7/1JrwXDmhy8eD9ydk98F65d23F73aKtnP0/s/lgsj5A/AL2d0P/DfPw/XDYDi714Wzb+O0pV9TOD9qFrysdyM4BzSD+5cJ8jI4qVb6O3s3gLOPHA+s16M+XJ93gufYOrhXz4azSzycg1vCs3WpfKf9cH0v59K7Ycp2yYXlIq5RneE5oO0l6Fk+XfqX75Fa214y9le94T29G65JA7VxktVxdKoO7+ZVqr/0gBoENxbo2LFjUKHDnIuEjeBEm82m1rORrFhm1GOEOE0xajDUTKgpkTxISMw8wEBQhjQEtgkU9sdFuFy6QtBhz2jy1OqzjKEQnIlkuAQJjQTFTJYsC9aGwnG45MUgIkajf/rpp3dc+BxKCBmHeBhhPA4gOTB5HB3MDPqkCcjlIFxmEpi/PNRgpE55nBAmpycIPtEYvcfvfTv2MDTczcaWjEjnIlzmXWJYAH04PBZGxiFMTk8IuBmoo3cNODpXhu/cQTkSflDuBkxvwsWxDDcguPKfSz5CPYXt04AwOT0JYC6mL9pBZbqMehHOoS3htz4hG34+YNCvVL58eZVWhQTFfEzMDnC/G1yGcf8Ik9OTAOZa/7K92p3EVux5OIY1BVw2vTCM1MDcR9WqVVOzW3RuM7kbl6DQwU2Hdyj7kJ4GhMnpCYH31G44+lSHrUs5eE+E/j74oQA6tjkTxuBMpr7l1kuMQWKgIqfcH4eV+08ywuT0BMF7bBM8e9I/zf40g1P6nHZnwjmmwWXuJ4YcMKI6jEeLMDmF8dSDAYpc50YwVOBxigV6khEmpzDCCCMkESanMMIIIwQB/H8QSK0ByGIzdwAAAABJRU5ErkJggg==';

    const DB_NAME = 'LaminoirShArretDB_v6';
    const DB_VERSION = 1;
    const STORE_NAME = 'sh_arret_store';
    const STATE_DOC_ID = 'master_state';
    const SESSION_KEY = 'sh_arret_session_v6';
    const CHANNEL_NAME = 'laminoir_sh_arret_bc_v6';

    const ZONE_SUGGESTIONS = [
      'GROUPE 450',
      'GROUPE 360',
      'GROUPE 320',
      'MONOBLOC',
      'AUXILIAIRES DU LAMINOIR',
      'EMBALLAGE',
      'PRODUCTION',
      'ZONE Emballage',
      'ZONE FOUR- PRODUCTION',
      'Atelier Guides',
      'Atelier Guides réaliser',
      'ELECTRICAL'
    ];

    const DEFAULT_SECTIONS = [
      { id: 'SOUDEUR', name: 'Equip soudeur', code: 'SOU', color: 'bg-orange-100 text-orange-900 border-orange-300' },
      { id: 'MECHANIC', name: 'Equip Mechanic', code: 'MEC', color: 'bg-sky-100 text-sky-900 border-sky-300' },
      { id: 'HYD', name: 'Equip Hyd', code: 'HYD', color: 'bg-cyan-100 text-cyan-900 border-cyan-300' },
      { id: 'PRODUCTION', name: 'Equip Production', code: 'PRD', color: 'bg-indigo-100 text-indigo-900 border-indigo-300' },
      { id: 'EMBALLAGE', name: 'Equip Emballage', code: 'EMB', color: 'bg-teal-100 text-teal-900 border-teal-300' },
      { id: 'FOUR', name: 'Equip Four', code: 'FOR', color: 'bg-rose-100 text-rose-900 border-rose-300' },
      { id: 'MONOBLOC', name: 'Equip Monobloc', code: 'MON', color: 'bg-purple-100 text-purple-900 border-purple-300' },
      { id: 'GUIDES', name: 'Equip Guides', code: 'GUI', color: 'bg-emerald-100 text-emerald-900 border-emerald-300' },
      { id: 'ELECTRIC', name: 'Equip Electric', code: 'ELE', color: 'bg-amber-100 text-amber-900 border-amber-300' }
    ];

    const WORK_STATUSES = [
      { id: 'PLANNED', fr: 'Planifié', en: 'Planned', badge: 'bg-slate-100 text-slate-800 border-slate-300' },
      { id: 'IN_PROGRESS', fr: 'En cours', en: 'In Progress', badge: 'bg-blue-100 text-blue-900 border-blue-300' },
      { id: 'WAITING_PARTS', fr: 'Attente pièces', en: 'Waiting for Parts', badge: 'bg-amber-100 text-amber-900 border-amber-300' },
      { id: 'ON_HOLD', fr: 'En attente / Hold', en: 'On Hold', badge: 'bg-purple-100 text-purple-900 border-purple-300' },
      { id: 'COMPLETED', fr: 'Terminé', en: 'Completed', badge: 'bg-emerald-100 text-emerald-900 border-emerald-300' }
    ];

    const REPORT_CATALOG = [
      {
        id: 1,
        fr: { title: '1. Synthèse Globale Arrêt SH-ARRET', desc: 'Avancement global, répartition par section et taux de complétion.' },
        en: { title: '1. SH-ARRET Shutdown Global Summary', desc: 'Overall progress, breakdown by section, and completion rate.' }
      },
      {
        id: 2,
        fr: { title: '2. Planning Complet des Travaux SH-ARRET', desc: 'Liste compacte des interventions, dates, durées et statuts.' },
        en: { title: '2. Complete SH-ARRET Work Schedule', desc: 'Compact list of work orders, dates, durations, and statuses.' }
      },
      {
        id: 3,
        fr: { title: '3. Travaux en Cours d’Exécution', desc: 'Interventions démarrées sur le terrain avec pourcentage d’avancement.' },
        en: { title: '3. Work in Progress', desc: 'Field work orders currently started with completion percentage.' }
      },
      {
        id: 4,
        fr: { title: '4. Bloquages — Attente Pièces (Waiting for Parts)', desc: 'Travaux immobilisés en attente de pièces de rechange.' },
        en: { title: '4. Blockages — Waiting for Parts', desc: 'Work orders halted awaiting spare parts.' }
      },
      {
        id: 5,
        fr: { title: '5. Travaux en Attente / Suspension (On Hold)', desc: 'Interventions mises en pause ou nécessitant consignation.' },
        en: { title: '5. Work On Hold / Suspended', desc: 'Paused work orders or jobs requiring lockout/tagout.' }
      },
      {
        id: 6,
        fr: { title: '6. Travaux Terminés', desc: 'Liste des travaux achevés avec leur durée réelle.' },
        en: { title: '6. Completed Work', desc: 'List of finished jobs with their actual duration.' }
      },
      {
        id: 7,
        fr: { title: '7. Interventions Clôturées (Terminées)', desc: 'Liste des travaux achevés et validés de l’arrêt laminoir.' },
        en: { title: '7. Closed Work Orders (Completed)', desc: 'List of finished and validated rolling mill shutdown work orders.' }
      },
      {
        id: 8,
        fr: { title: '8. Répartition par Section de Maintenance', desc: 'Charge horaire et volume de tâches par section (Titre).' },
        en: { title: '8. Breakdown by Maintenance Section', desc: 'Hourly workload and task volume by section (Title).' }
      },
      {
        id: 9,
        fr: { title: '9. Charge Équipes & Mécaniciens', desc: 'Affectation des équipes et mécaniciens par zone.' },
        en: { title: '9. Teams & Mechanics Workload', desc: 'Assignment of teams and mechanics by zone.' }
      },
      {
        id: 10,
        fr: { title: '10. Équipements Critiques & Zones', desc: 'Interventions groupées par équipement et zone du laminoir.' },
        en: { title: '10. Critical Equipment & Zones', desc: 'Work orders grouped by rolling mill equipment and zone.' }
      },
      {
        id: 11,
        fr: { title: '11. Heures Planifiées vs Avancement', desc: 'Analyse des heures estimées par section et statut.' },
        en: { title: '11. Planned Hours vs. Progress', desc: 'Analysis of estimated hours by section and status.' }
      },
      {
        id: 12,
        fr: { title: '12. Journal d’Historique Maintenance', desc: 'Trace des événements, modifications et observations de maintenance.' },
        en: { title: '12. Maintenance History Log', desc: 'Audit trail of maintenance events, updates, and observations.' }
      }
    ];

    const STRINGS = {
      en: {
        brand: 'LAMINOIR SH-ARRET',
        brandSub: 'Rolling Mill Shutdown Maintenance Management System',
        signIn: 'Sign In',
        signOut: 'Sign Out',
        loginTitle: 'SH-ARRET Access Sign In',
        loginSub: 'Sign in with your assigned role or section account.',
        accountLabel: 'Account / Username',
        passwordLabel: 'Password',
        adminPasswordPolicy: 'Only Bureau des Méthodes can set or modify passwords for sections and user accounts.',
        navDashboard: 'Dashboard',
        navPlanning: 'PLANNING DES TRAVAUX DE LA MAINTENANCE DU LAMINOIR SH-ARRET',
        navExecution: 'Mechanic Work Execution',
        navTeams: 'Team & Mechanic Mgmt',
        navEquipSections: 'Equipment & Sections',
        navHistory: 'Maintenance History',
        navReports: 'Report',
        navSettings: 'Settings & Backup',
        newWorkOrder: '+ New Work Order',
        editWorkOrder: 'Edit Work Order',
        saveWorkOrder: 'Save Work Order',
        deleteItem: 'Delete',
        cancel: 'Cancel',
        confirmDelete: 'Confirm Delete',
        sectionTitle: 'Maintenance Section (Title)',
        jobSubtitles: 'Jobs / Subtasks (Subtitles)',
        addRowWiseCheckbox: 'Add each non-empty line row-wise as a separate work-order row/line',
        deleteHistoryRecord: 'Delete History Record',
        deleteActivityHistory: 'Delete Activity History',
        deleteAllHistory: 'Delete All History'
      },
      fr: {
        brand: 'LAMINOIR SH-ARRET',
        brandSub: 'Système de Gestion de Maintenance d’Arrêt Laminoir',
        signIn: 'Connexion',
        signOut: 'Déconnexion',
        loginTitle: 'Connexion Système SH-ARRET',
        loginSub: 'Connectez-vous avec votre compte rôle ou section de maintenance.',
        accountLabel: 'Compte / Identifiant',
        passwordLabel: 'Mot de passe',
        adminPasswordPolicy: 'Seul le Bureau des Méthodes peut définir ou modifier les mots de passe des sections et comptes.',
        navDashboard: 'Tableau de bord',
        navPlanning: 'PLANNING DES TRAVAUX DE LA MAINTENANCE DU LAMINOIR SH-ARRET',
        navExecution: 'Exécution Travaux Mécanicien',
        navTeams: 'Équipes & Mécaniciens',
        navEquipSections: 'Équipements & Sections',
        navHistory: 'Historique Maintenance',
        navReports: 'Rapport',
        navSettings: 'Paramètres & Sauvegarde',
        newWorkOrder: '+ Nouvelle Intervention',
        editWorkOrder: 'Modifier Intervention',
        saveWorkOrder: 'Enregistrer',
        deleteItem: 'Supprimer',
        cancel: 'Annuler',
        confirmDelete: 'Confirmer la suppression',
        sectionTitle: 'Section de Maintenance (Titre)',
        jobSubtitles: 'Travaux / Sous-tâches (Sous-titres)',
        addRowWiseCheckbox: 'Ajouter chaque ligne non vide en ligne séparée (row-wise)',
        deleteHistoryRecord: 'Supprimer Ligne Historique',
        deleteActivityHistory: 'Supprimer Historique Activité',
        deleteAllHistory: 'Supprimer Tout l’Historique'
      }
    };

    // -------------------------------------------------------------------------
    // DEFAULT APPLICATION STATE
    // -------------------------------------------------------------------------
    function buildDefaultState() {
      const isoNow = new Date().toISOString();
      const today = todayIsoLocal();

      const initialTasks = [
        {
          id: 'SH-WO-101',
          code: 'SH-MEC-01',
          section: 'MECHANIC',
          subJobs: [
            'Dépose chapeaux et contrôle paliers d’appui cage dégrossisseuse',
            'Vérification alignement allonges et calage axial',
            'Remontage et serrage au couple dynamométrique'
          ],
          equipment: 'Cage Dégrossisseuse N°1',
          zone: 'GROUPE 450',
          team: 'Equip Mechanic',
          mechanic: 'Rachid Alaoui',
          priority: '',
          status: 'IN_PROGRESS',
          progress: 50,
          startDate: today,
          endDate: today,
          estHours: 6,
          observation: 'Démontage chapeau réalisé, portées saines.',
          supervisorDecision: '',
          createdAt: isoNow,
          updatedAt: isoNow,
          history: [
            {
              id: 'H-101-1',
              timestamp: isoNow,
              actor: 'admin',
              section: 'MECHANIC',
              summary: 'Création SH-MEC-01 — Section Mechanic (Mécanique) (3 sous-tâches)',
              detail: 'Dépose chapeaux, alignement allonges, remontage couple.'
            },
            {
              id: 'H-101-2',
              timestamp: isoNow,
              actor: 'mechanic',
              section: 'MECHANIC',
              summary: 'Démarrage travail (START WORK) — Avancement 50%',
              detail: 'Contrôle paliers en cours sur cage N°1.'
            }
          ]
        },
        {
          id: 'SH-WO-102',
          code: 'SH-ELE-02',
          section: 'ELECTRIC',
          subJobs: [
            'Mesure isolement et contrôle connexions variateur principal',
            'Nettoyage armoire puissance et contrôle capteurs fin de course'
          ],
          equipment: 'Variateur & Moteur Principal',
          zone: 'ELECTRICAL',
          team: 'Equip Electric',
          mechanic: 'Samir Berrada',
          priority: '',
          status: 'PLANNED',
          progress: 0,
          startDate: today,
          endDate: today,
          estHours: 4.5,
          observation: '',
          supervisorDecision: '',
          createdAt: isoNow,
          updatedAt: isoNow,
          history: [
            {
              id: 'H-102-1',
              timestamp: isoNow,
              actor: 'admin',
              section: 'ELECTRIC',
              summary: 'Création SH-ELE-02 — Section Electric (Électrique) (2 sous-tâches)',
              detail: 'Contrôle variateur et capteurs.'
            }
          ]
        },
        {
          id: 'SH-WO-103',
          code: 'SH-HYD-03',
          section: 'HYD',
          subJobs: [
            'Remplacement éléments filtrants retour et pression centrale hyd',
            'Vérification précharge accumulateurs et étanchéité distributeurs'
          ],
          equipment: 'Centrale Hydraulique Principale',
          zone: 'AUXILIAIRES DU LAMINOIR',
          team: 'Equip Hyd',
          mechanic: 'Imane Tazi',
          priority: '',
          status: 'WAITING_PARTS',
          progress: 35,
          startDate: today,
          endDate: today,
          estHours: 3,
          observation: 'En attente joint torique haute pression.',
          supervisorDecision: '',
          createdAt: isoNow,
          updatedAt: isoNow,
          history: [
            {
              id: 'H-103-1',
              timestamp: isoNow,
              actor: 'hyd',
              section: 'HYD',
              summary: 'Statut passé en WAITING_PARTS (35%)',
              detail: 'Joint torique HP commandé au magasin.'
            }
          ]
        },
        {
          id: 'SH-WO-104',
          code: 'SH-FOR-04',
          section: 'FOUR',
          subJobs: [
            'Inspection réfractaires soles et brûleurs zone de chauffe',
            'Nettoyage récupérateur thermique et contrôle thermocouples'
          ],
          equipment: 'Four de Réchauffage',
          zone: 'ZONE FOUR- PRODUCTION',
          team: 'Equip Four',
          mechanic: 'Omar Kettani',
          priority: '',
          status: 'COMPLETED',
          progress: 100,
          startDate: today,
          endDate: today,
          estHours: 8,
          observation: 'Travaux four terminés, prêt pour validation Director.',
          supervisorDecision: '',
          createdAt: isoNow,
          updatedAt: isoNow,
          history: [
            {
              id: 'H-104-1',
              timestamp: isoNow,
              actor: 'four',
              section: 'FOUR',
              summary: 'Travail terminé (FINISH WORK — 100%)',
              detail: 'Inspection réfractaires et nettoyage récupérateur achevés.'
            }
          ]
        }
      ];

      return {
        lang: 'fr',
        managerCanEdit: false,
        users: [
          { id: 'u-methodes', username: 'methodes', name: 'Bureau des Méthodes', role: 'ADMIN', section: 'ALL', password: 'methodes' },
          { id: 'u-admin', username: 'admin', name: 'Manager', role: 'MANAGER', section: 'ALL', password: 'admin' },
          { id: 'u-sup', username: 'supervisor', name: 'Director', role: 'SUPERVISOR', section: 'ALL', password: 'sup' },
          { id: 'u-soudeur', username: 'soudeur', name: 'Soudeur', role: 'TEAM', section: 'SOUDEUR', password: 'soudeur' },
          { id: 'u-mechanic', username: 'mechanic', name: 'Mechanic', role: 'TEAM', section: 'MECHANIC', password: 'mechanic' },
          { id: 'u-hyd', username: 'hyd', name: 'Hyd', role: 'TEAM', section: 'HYD', password: 'hyd' },
          { id: 'u-production', username: 'production', name: 'Production', role: 'TEAM', section: 'PRODUCTION', password: 'production' },
          { id: 'u-emballage', username: 'emballage', name: 'Emballage', role: 'TEAM', section: 'EMBALLAGE', password: 'emballage' },
          { id: 'u-four', username: 'four', name: 'Four', role: 'TEAM', section: 'FOUR', password: 'four' },
          { id: 'u-monobloc', username: 'monobloc', name: 'Monobloc', role: 'TEAM', section: 'MONOBLOC', password: 'monobloc' },
          { id: 'u-guides', username: 'guides', name: 'Guides', role: 'TEAM', section: 'GUIDES', password: 'guides' },
          { id: 'u-electric', username: 'electric', name: 'Electric', role: 'TEAM', section: 'ELECTRIC', password: 'electric' }
        ],
        sections: DEFAULT_SECTIONS,
        tasks: initialTasks,
        teams: [
          { id: 'TM-1', name: 'Equip Mechanic', section: 'MECHANIC', lead: 'Rachid Alaoui', shift: 'Arrêt SH' },
          { id: 'TM-2', name: 'Equip Electric', section: 'ELECTRIC', lead: 'Samir Berrada', shift: 'Arrêt SH' },
          { id: 'TM-3', name: 'Equip Hyd', section: 'HYD', lead: 'Imane Tazi', shift: 'Arrêt SH' },
          { id: 'TM-4', name: 'Equip Four', section: 'FOUR', lead: 'Omar Kettani', shift: 'Arrêt SH' }
        ],
        mechanics: [
          { id: 'MC-1', name: 'Rachid Alaoui', section: 'MECHANIC', team: 'Equip Mechanic', specialty: 'Cages & Paliers' },
          { id: 'MC-2', name: 'Samir Berrada', section: 'ELECTRIC', team: 'Equip Electric', specialty: 'HT/BT & Variateurs' },
          { id: 'MC-3', name: 'Imane Tazi', section: 'HYD', team: 'Equip Hyd', specialty: 'Centrales & Vérins' },
          { id: 'MC-4', name: 'Omar Kettani', section: 'FOUR', team: 'Equip Four', specialty: 'Réfractaires & Brûleurs' },
          { id: 'MC-5', name: 'Hassan Lahlou', section: 'GUIDES', team: 'Equip Mechanic', specialty: 'Boîtes Guides' },
          { id: 'MC-6', name: 'Salma Fassi', section: 'MONOBLOC', team: 'Equip Mechanic', specialty: 'Bloc Finisseur' }
        ],
        equipment: [
          { id: 'EQ-101', code: 'CAG-01', name: 'Cage Dégrossisseuse N°1', section: 'MECHANIC', zone: 'GROUPE 450' },
          { id: 'EQ-102', code: 'VAR-01', name: 'Variateur & Moteur Principal', section: 'ELECTRIC', zone: 'ELECTRICAL' },
          { id: 'EQ-103', code: 'HYD-01', name: 'Centrale Hydraulique Principale', section: 'HYD', zone: 'AUXILIAIRES DU LAMINOIR' },
          { id: 'EQ-104', code: 'FUR-01', name: 'Four de Réchauffage', section: 'FOUR', zone: 'ZONE FOUR- PRODUCTION' },
          { id: 'EQ-105', code: 'MBL-01', name: 'Bloc Finisseur Monobloc', section: 'MONOBLOC', zone: 'MONOBLOC' },
          { id: 'EQ-106', code: 'GDE-01', name: 'Guides Entrée / Sortie Cages', section: 'GUIDES', zone: 'Atelier Guides' }
        ],
        syncSettings: {
          endpointUrl: '',
          autoSync: false,
          lastSyncAt: null,
          lastSyncMessage: 'Local IndexedDB ready'
        },
        auditLog: []
      };
    }

    // -------------------------------------------------------------------------
    // INDEXEDDB + BROADCAST CHANNEL + REMOTE SYNC
    // -------------------------------------------------------------------------
    function openShArretDb() {
      return new Promise((resolve, reject) => {
        if (!('indexedDB' in window)) {
          reject(new Error('IndexedDB unavailable'));
          return;
        }
        const req = indexedDB.open(DB_NAME, DB_VERSION);
        req.onupgradeneeded = (e) => {
          const db = e.target.result;
          if (!db.objectStoreNames.contains(STORE_NAME)) {
            db.createObjectStore(STORE_NAME);
          }
        };
        req.onsuccess = () => resolve(req.result);
        req.onerror = () => reject(req.error);
      });
    }

    async function loadFromIndexedDb() {
      try {
        const db = await openShArretDb();
        return await new Promise((resolve, reject) => {
          const tx = db.transaction(STORE_NAME, 'readonly');
          const store = tx.objectStore(STORE_NAME);
          const getReq = store.get(STATE_DOC_ID);
          getReq.onsuccess = () => resolve(getReq.result || null);
          getReq.onerror = () => reject(getReq.error);
          tx.oncomplete = () => db.close();
        });
      } catch (_) {
        try {
          const raw = localStorage.getItem(DB_NAME);
          return raw ? JSON.parse(raw) : null;
        } catch (__) {
          return null;
        }
      }
    }

    async function saveToIndexedDb(stateObj) {
      try {
        localStorage.setItem(DB_NAME, JSON.stringify(stateObj));
      } catch (_) {}
      try {
        const db = await openShArretDb();
        await new Promise((resolve, reject) => {
          const tx = db.transaction(STORE_NAME, 'readwrite');
          const store = tx.objectStore(STORE_NAME);
          store.put(stateObj, STATE_DOC_ID);
          tx.oncomplete = () => { db.close(); resolve(); };
          tx.onerror = tx.onabort = () => { db.close(); reject(tx.error); };
        });
      } catch (_) {}
    }

    const tabId = 'tab_' + Math.random().toString(36).slice(2, 10);
    let bc = null;
    let isRemoteApplying = false;

    function setupBroadcastSync() {
      if ('BroadcastChannel' in window) {
        bc = new BroadcastChannel(CHANNEL_NAME);
        bc.onmessage = async (event) => {
          if (!event.data || event.data.type !== 'SH_ARRET_SYNC' || event.data.sourceId === tabId) return;
          isRemoteApplying = true;
          try {
            const fresh = await loadFromIndexedDb();
            if (fresh) {
              appState = normalizeAppState(fresh);
              await saveToIndexedDb(appState);
              renderApp();
              showToast(appState.lang === 'en' ? 'Data synchronized in real time.' : 'Données synchronisées en temps réel.', 'info');
            }
          } finally {
            isRemoteApplying = false;
          }
        };
      }
    }

    function broadcastUpdate() {
      if (bc && !isRemoteApplying) {
        bc.postMessage({ type: 'SH_ARRET_SYNC', sourceId: tabId, at: Date.now() });
      }
    }

    async function syncRemoteEndpoint() {
      const cfg = appState.syncSettings || {};
      if (!cfg.endpointUrl || !cfg.endpointUrl.trim()) {
        appState.syncSettings.lastSyncAt = new Date().toISOString();
        appState.syncSettings.lastSyncMessage = 'Local IndexedDB + BroadcastChannel active';
        return;
      }
      try {
        const res = await fetch(cfg.endpointUrl.trim(), {
          method: 'POST',
          signal: AbortSignal.timeout ? AbortSignal.timeout(10000) : undefined,
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            system: 'LAMINOIR_SH_ARRET',
            timestamp: new Date().toISOString(),
            data: appState
          })
        });
        appState.syncSettings.lastSyncAt = new Date().toISOString();
        appState.syncSettings.lastSyncMessage = res.ok ? `Synced (${res.status})` : `Server HTTP ${res.status}`;
      } catch (_) {
        appState.syncSettings.lastSyncAt = new Date().toISOString();
        appState.syncSettings.lastSyncMessage = 'Remote unreachable (saved locally)';
      }
    }

    // -------------------------------------------------------------------------
    // STATE NORMALIZATION & DATE / SCHEDULE HELPERS
    // -------------------------------------------------------------------------
    let appState = buildDefaultState();
    let activeUser = null;
    let currentView = 'dashboard';
    let selectedReportId = 1;
    let filterState = {
      search: '',
      section: 'ALL',
      status: 'ALL',
      dateStart: '',
      dateEnd: ''
    };
    let selectedPlanKeys = new Set();
    let selectedHistKeys = new Set();

    function msg(key) {
      const lang = appState.lang === 'en' ? 'en' : 'fr';
      return (STRINGS[lang] && STRINGS[lang][key]) || STRINGS.en[key] || key;
    }

    function esc(val) {
      if (val === null || val === undefined) return '';
      return String(val)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function firstWordOnly(label) {
      if (!label) return '';
      if (label === 'Bureau des Méthodes') return label;
      const cleaned = String(label).replace(/[()\[\]]+/g, ' ').trim().split(/\s+/)[0] || '';
      if (/^administrator$/i.test(cleaned)) return 'Manager';
      return cleaned;
    }

    function displayUserLabel(u) {
      if (!u) return '';
      if (u.role === 'SUPERVISOR' || /^supervisor$/i.test(u.name) || /^superviseur$/i.test(u.name)) {
        return 'Director';
      }
      if (u.id === 'u-methodes') return 'Bureau des Méthodes';
      if (u.role === 'MANAGER' || u.role === 'ADMIN' && /^administrator$/i.test(u.name) || /^administrator$/i.test(u.name) || /^admin$/i.test(u.name)) {
        return 'Manager';
      }
      return firstWordOnly(u.name);
    }

    function parseIsoDay(isoStr) {
      const m = /^(\d{4})-(\d{2})-(\d{2})$/.exec(String(isoStr || '').trim());
      if (!m) return null;
      const dt = new Date(Date.UTC(Number(m[1]), Number(m[2]) - 1, Number(m[3])));
      return Number.isNaN(dt.getTime()) ? null : dt;
    }

    function formatIsoDay(dt) {
      const y = dt.getUTCFullYear();
      const m = String(dt.getUTCMonth() + 1).padStart(2, '0');
      const d = String(dt.getUTCDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function todayIsoLocal() {
      const n = new Date();
      return formatIsoDay(new Date(Date.UTC(n.getFullYear(), n.getMonth(), n.getDate())));
    }

    function formatDdMmYyyy(isoStr) {
      const m = /^(\d{4})-(\d{2})-(\d{2})$/.exec(String(isoStr || '').trim());
      if (!m) return String(isoStr || '');
      return `${m[3]}-${m[2]}-${m[1]}`;
    }

    function getDayName(isoStr, lang = 'fr') {
      const dt = parseIsoDay(isoStr);
      if (!dt) return '';
      const frDays = ['Dimanche', 'Lundi', 'Mardi', 'Mercredi', 'Jeudi', 'Vendredi', 'Samedi'];
      const enDays = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'];
      const idx = dt.getUTCDay();
      return lang === 'en' ? enDays[idx] : frDays[idx];
    }

    // Builds list of ISO dates (YYYY-MM-DD) spanning across active filters & job dates
    function buildScheduleDaySpan(tasks) {
      const todayIso = todayIsoLocal();
      const dates = [];

      if (filterState.dateStart && parseIsoDay(filterState.dateStart)) {
        dates.push(filterState.dateStart);
      }
      if (filterState.dateEnd && parseIsoDay(filterState.dateEnd)) {
        dates.push(filterState.dateEnd);
      }

      tasks.forEach((task) => {
        (task.jobDetails || []).forEach((d) => {
          if (d.startDate && parseIsoDay(d.startDate)) dates.push(d.startDate);
          if (d.endDate && parseIsoDay(d.endDate)) dates.push(d.endDate);
        });
      });

      if (dates.length === 0) {
        dates.push(todayIso);
      }

      dates.sort();
      let startDt = parseIsoDay(dates[0]) || parseIsoDay(todayIso);
      let endDt = parseIsoDay(dates[dates.length - 1]) || startDt;

      if (filterState.dateStart && parseIsoDay(filterState.dateStart)) {
        startDt = parseIsoDay(filterState.dateStart);
      }
      if (filterState.dateEnd && parseIsoDay(filterState.dateEnd)) {
        endDt = parseIsoDay(filterState.dateEnd);
      }

      if (endDt.getTime() < startDt.getTime()) {
        endDt = startDt;
      }

      // Cap span to at most 45 days for table legibility
      const maxSpanDays = 45;
      const result = [];
      const cursor = new Date(startDt.getTime());
      while (cursor.getTime() <= endDt.getTime() && result.length < maxSpanDays) {
        result.push(formatIsoDay(cursor));
        cursor.setUTCDate(cursor.getUTCDate() + 1);
      }
      if (result.length === 0) {
        result.push(formatIsoDay(startDt));
      }
      return result;
    }

    function isDayWithinJobRange(dayIso, startIso, endIso) {
      const dayDt = parseIsoDay(dayIso);
      if (!dayDt) return false;
      const sIso = startIso || endIso;
      const eIso = endIso || startIso;
      const sDt = parseIsoDay(sIso);
      const eDt = parseIsoDay(eIso);
      if (!sDt && !eDt) return false;
      const lo = sDt && eDt ? (sDt.getTime() <= eDt.getTime() ? sDt : eDt) : (sDt || eDt);
      const hi = sDt && eDt ? (sDt.getTime() >= eDt.getTime() ? sDt : eDt) : (eDt || sDt);
      return dayDt.getTime() >= lo.getTime() && dayDt.getTime() <= hi.getTime();
    }

    function splitJobLines(raw) {
      if (!raw) return [];
      return String(raw)
        .split(/\r?\n/)
        .map((line) => line.replace(/^\s*(?:[-*•]+|\d+[.)])\s*/, '').trim())
        .filter((line) => line.length > 0);
    }

    function getSectionObj(sectionId) {
      const list = appState.sections || DEFAULT_SECTIONS;
      return list.find((s) => s.id === sectionId) || { id: sectionId, name: sectionId, code: sectionId.slice(0, 3), color: 'bg-slate-100 text-slate-900 border-slate-300' };
    }

    function getStatusObj(statusId) {
      return WORK_STATUSES.find((w) => w.id === statusId) || WORK_STATUSES[0];
    }

    function isAdminRole() {
      return activeUser && activeUser.role === 'ADMIN';
    }

    function isSupervisorOrAdmin() {
      return Boolean(activeUser && ['ADMIN', 'SUPERVISOR', 'MANAGER'].includes(activeUser.role));
    }

    // Bureau des Méthodes always; Manager only when granted in Settings; Director never
    function canManageWork() {
      if (!activeUser) return false;
      return activeUser.role === 'ADMIN' || (activeUser.role === 'MANAGER' && appState.managerCanEdit === true);
    }

    function canEditTask(task) {
      return canManageWork();
    }

    const ALLOWED_HOLD_PARTS_SECTIONS = new Set([
      'SOUDEUR', 'MECHANIC', 'HYD', 'PRODUCTION', 'EMBALLAGE', 'FOUR', 'MONOBLOC', 'GUIDES', 'ELECTRIC'
    ]);

    function canRunJobActions(task) {
      if (!activeUser || !task) return false;
      if (canManageWork()) return true;
      return activeUser.role === 'TEAM' &&
        String(activeUser.section || '').toUpperCase() === String(task.section || '').toUpperCase();
    }

    function canApplyHoldOrWaitingParts(task) {
      if (!activeUser || !task) return false;
      if (canManageWork()) return true;
      const sec = String(task.section || '').toUpperCase();
      return activeUser.role === 'TEAM' &&
        ALLOWED_HOLD_PARTS_SECTIONS.has(sec) &&
        String(activeUser.section || '').toUpperCase() === sec;
    }

    const TEAM_OPTIONS = {
      SOUDEUR: 'Equip soudeur', MECHANIC: 'Equip Mechanic', HYD: 'Equip Hyd',
      PRODUCTION: 'Equip Production', EMBALLAGE: 'Equip Emballage', FOUR: 'Equip Four',
      MONOBLOC: 'Equip Monobloc', GUIDES: 'Equip Guides', ELECTRIC: 'Equip Electric'
    };

    function toTeamOption(team, section) {
      if (!team) return '';
      return /^Équipe (Mécanique|Électrique|Hydraulique|Four) SH$/.test(team) ? (TEAM_OPTIONS[section] || '') : team;
    }

    function teamOptionsHtml(selected) {
      const names = appState.teams.map((t) => t.name);
      if (selected && !names.includes(selected)) names.push(selected);
      return ['', ...names]
        .map((t) => `<option value="${esc(t)}" ${t === selected ? 'selected' : ''}>${esc(t || '—')}</option>`)
        .join('');
    }

    function buildJobDetails(item, count) {
      const today = todayIsoLocal();
      return Array.from({ length: count }, (_, i) => {
        const saved = Array.isArray(item.jobDetails) ? item.jobDetails[i] : null;
        const d = saved || { ...item, estHours: i === 0 ? item.estHours : '' };
        const status = d.status === 'PENDING_APPROVAL' ? 'COMPLETED' : (d.status || 'PLANNED');
        const startDate = d.startDate || today;
        return {
          startDate,
          endDate: d.endDate || startDate,
          startAt: d.startAt || (d.status === 'PENDING_APPROVAL' && d.startDate ? `${d.startDate}T00:00:00.000Z` : ''),
          endAt: d.endAt || (d.status === 'PENDING_APPROVAL' && d.endDate ? `${d.endDate}T00:00:00.000Z` : ''),
          actualHours: Number.isFinite(Number(d.actualHours)) && d.actualHours !== '' ? Number(d.actualHours) : '',
          estHours: d.estHours === '' || d.estHours === undefined || d.estHours === null ? '' : Number(d.estHours),
          priority: ['1', '2', '3', '4', '5'].includes(String(d.priority)) ? String(d.priority) : '',
          status,
          progress: status === 'COMPLETED' ? 100 : Math.max(0, Math.min(100, Number(d.progress) || 0))
        };
      });
    }

    function summarizeJobs(jobs) {
      const all = jobs.map((j) => j.status);
      let status = 'PLANNED';
      if (all.every((x) => x === all[0])) status = all[0];
      else if (all.includes('WAITING_PARTS')) status = 'WAITING_PARTS';
      else if (all.includes('ON_HOLD')) status = 'ON_HOLD';
      else if (all.every((x) => x === 'COMPLETED')) status = 'COMPLETED';
      else if (all.some((x) => x !== 'PLANNED')) status = 'IN_PROGRESS';
      const hours = jobs.filter((j) => j.estHours !== '');
      return {
        status,
        progress: Math.round(jobs.reduce((a, j) => a + j.progress, 0) / jobs.length),
        startDate: jobs.map((j) => j.startDate).sort()[0],
        endDate: jobs.map((j) => j.endDate).sort().pop(),
        estHours: hours.length ? hours.reduce((a, j) => a + j.estHours, 0) : '',
        priority: jobs.map((j) => j.priority).filter(Boolean).sort()[0] || ''
      };
    }

    function normalizeTaskItem(tItem) {
      let subJobs = Array.isArray(tItem.subJobs) ? tItem.subJobs.map((x) => String(x).trim()).filter(Boolean) : [];
      if (subJobs.length === 0) {
        const fallback = splitJobLines(tItem.nomDeLaTache || tItem.title || tItem.description || '');
        subJobs = fallback.length > 0 ? fallback : ['Intervention de maintenance SH-ARRET'];
      }
      const section = tItem.section || 'MECHANIC';
      const prio = ['1', '2', '3', '4', '5'].includes(String(tItem.priority || '').trim())
        ? String(tItem.priority).trim()
        : '';
      const jobDetails = buildJobDetails(tItem, subJobs.length);
      return {
        id: tItem.id || ('SH-WO-' + Math.random().toString(36).slice(2, 7).toUpperCase()),
        code: tItem.code || ('SH-' + section.slice(0, 3) + '-' + Math.floor(10 + Math.random() * 89)),
        section,
        subJobs,
        equipment: tItem.equipment || 'Équipement Laminoir',
        zone: tItem.zone !== undefined ? String(tItem.zone) : '',
        team: toTeamOption(tItem.team, section),
        mechanic: tItem.mechanic || '',
        priority: prio,
        status: tItem.status === 'PENDING_APPROVAL' ? 'COMPLETED' : (tItem.status || 'PLANNED'),
        progress: typeof tItem.progress === 'number' ? Math.max(0, Math.min(100, tItem.progress)) : 0,
        startDate: tItem.startDate || todayIsoLocal(),
        endDate: tItem.endDate || tItem.startDate || todayIsoLocal(),
        estHours: tItem.estHours !== '' && tItem.estHours !== undefined ? Number(tItem.estHours) : '',
        observation: tItem.observation || '',
        supervisorDecision: tItem.supervisorDecision || '',
        createdAt: tItem.createdAt || new Date().toISOString(),
        updatedAt: tItem.updatedAt || new Date().toISOString(),
        history: Array.isArray(tItem.history) ? tItem.history : [],
        jobDetails,
        ...summarizeJobs(jobDetails)
      };
    }

    function defaultTeams() {
      return Object.entries(TEAM_OPTIONS).map(([section, name]) => ({ id: 'TM-' + section, name, section, shift: 'Arrêt SH' }));
    }

    function upgradeTeams(raw) {
      if (!Array.isArray(raw.teams)) return defaultTeams();
      if (raw.teamsV2) return raw.teams;
      const base = defaultTeams();
      return [...base, ...raw.teams.filter((t) => !/^TM-[1-4]$/.test(t.id) && !base.some((b) => b.name === t.name))];
    }

    function normalizeUsers(rawUsers, baseUsers) {
      const src = Array.isArray(rawUsers) && rawUsers.length > 0 ? rawUsers : baseUsers;
      const methodes = baseUsers.find((u) => u.id === 'u-methodes');
      const list = src.some((u) => u.id === 'u-methodes') ? src : [methodes, ...src];
      return list.map((raw) => {
        const u = raw.id === 'u-admin' && raw.role === 'ADMIN' ? { ...raw, role: 'MANAGER' } : raw;
        const isDirectorAccount = u.role === 'SUPERVISOR' || /^supervisor$/i.test(u.name) || /^superviseur$/i.test(u.name);
        return {
          ...u,
          name: isDirectorAccount ? 'Director' : u.name
        };
      });
    }

    function normalizeAppState(raw) {
      const base = buildDefaultState();
      base.teams = defaultTeams();
      base.teamsV2 = true;
      if (!raw || typeof raw !== 'object') return { ...base, tasks: base.tasks.map(normalizeTaskItem) };
      return {
        lang: raw.lang === 'en' ? 'en' : 'fr',
        managerCanEdit: raw.managerCanEdit === true,
        users: normalizeUsers(raw.users, base.users),
        sections: (() => {
          const rawMap = new Map((Array.isArray(raw.sections) ? raw.sections : []).map((s) => [s.id, s]));
          const ordered = DEFAULT_SECTIONS.map((def) => {
            const existing = rawMap.get(def.id);
            return existing ? { ...existing, id: def.id, name: def.name, code: def.code } : def;
          });
          const custom = (Array.isArray(raw.sections) ? raw.sections : []).filter(
            (s) => !DEFAULT_SECTIONS.some((def) => def.id === s.id)
          );
          return [...ordered, ...custom];
        })(),
        tasks: Array.isArray(raw.tasks) ? raw.tasks.map(normalizeTaskItem) : base.tasks,
        teams: upgradeTeams(raw),
        teamsV2: true,
        mechanics: Array.isArray(raw.mechanics) ? raw.mechanics : base.mechanics,
        equipment: Array.isArray(raw.equipment) ? raw.equipment : base.equipment,
        syncSettings: { ...base.syncSettings, ...(raw.syncSettings || {}) },
        auditLog: Array.isArray(raw.auditLog) ? raw.auditLog : []
      };
    }

    async function commitState(opts = {}) {
      appState = normalizeAppState(appState);
      await saveToIndexedDb(appState);
      broadcastUpdate();
      if (opts.sync || (appState.syncSettings && appState.syncSettings.autoSync)) {
        await syncRemoteEndpoint();
        await saveToIndexedDb(appState);
      }
      if (!opts.noRender) {
        renderApp();
      }
    }

    // -------------------------------------------------------------------------
    // TOAST & CONFIRMATION MODAL
    // -------------------------------------------------------------------------
    function showToast(text, kind = 'success') {
      return;
    }

    function showModal(innerHtml) {
      const backdrop = document.getElementById('modal-backdrop');
      backdrop.innerHTML = `<div class="w-full max-w-2xl bg-white rounded-xl shadow-2xl border border-slate-200 overflow-hidden my-auto" onclick="event.stopPropagation()">${innerHtml}</div>`;
      translateTree(backdrop);
      backdrop.classList.remove('hidden');
      backdrop.classList.add('flex');
      let downOnBackdrop = false;
      backdrop.onmousedown = (e) => { downOnBackdrop = e.target === backdrop; };
      backdrop.onclick = () => { if (downOnBackdrop) hideModal(); };
    }

    function hideModal() {
      const backdrop = document.getElementById('modal-backdrop');
      backdrop.classList.add('hidden');
      backdrop.classList.remove('flex');
      backdrop.innerHTML = '';
      backdrop.onclick = null;
      backdrop.onmousedown = null;
    }

    function confirmActionModal({ title, prompt, extra = '', onConfirm }) {
      showModal(`
        <div class="px-5 py-3.5 bg-rose-50 border-b border-rose-200 flex items-center justify-between">
          <h3 class="text-sm sm:text-base font-extrabold text-rose-950">${esc(title)}</h3>
          <button type="button" id="m-x" class="text-rose-700 hover:text-rose-950 font-bold px-2 py-0.5 rounded">✕</button>
        </div>
        <div class="p-5 space-y-3">
          <p class="text-sm font-semibold text-slate-800">${esc(prompt)}</p>
          ${extra ? `<p class="text-xs text-slate-600 bg-slate-50 p-3 rounded-lg border border-slate-200">${esc(extra)}</p>` : ''}
          <div class="pt-3 border-t border-slate-100 flex items-center justify-end gap-2">
            <button type="button" id="m-cancel" class="px-4 py-2 rounded-lg border border-slate-300 text-slate-700 hover:bg-slate-50 text-xs sm:text-sm font-semibold">${esc(msg('cancel'))}</button>
            <button type="button" id="m-confirm" class="px-4 py-2 rounded-lg bg-rose-600 hover:bg-rose-700 text-white text-xs sm:text-sm font-bold">${esc(msg('confirmDelete'))}</button>
          </div>
        </div>
      `);
      document.getElementById('m-x').onclick = hideModal;
      document.getElementById('m-cancel').onclick = hideModal;
      document.getElementById('m-confirm').onclick = async () => {
        hideModal();
        if (typeof onConfirm === 'function') await onConfirm();
      };
    }

    // -------------------------------------------------------------------------
    // AUTHENTICATION
    // -------------------------------------------------------------------------
    function restoreSession() {
      try {
        const raw = sessionStorage.getItem(SESSION_KEY);
        if (!raw) return null;
        const parsed = JSON.parse(raw);
        return appState.users.find((u) => u.id === parsed.id) || null;
      } catch (_) {
        return null;
      }
    }

    function persistSession(userObj) {
      try {
        if (userObj) sessionStorage.setItem(SESSION_KEY, JSON.stringify({ id: userObj.id }));
        else sessionStorage.removeItem(SESSION_KEY);
      } catch (_) {}
    }

    async function doLogin(usernameVal, passwordVal) {
      const uVal = (usernameVal || '').trim().toLowerCase();
      const pVal = passwordVal || '';
      const found = appState.users.find((u) => u.username.toLowerCase() === uVal);
      if (!found || found.password !== pVal) {
        showToast(
          appState.lang === 'fr' ? 'Identifiant ou mot de passe invalide.' : 'Invalid username or password.',
          'error'
        );
        return;
      }
      activeUser = found;
      currentView = found.role === 'TEAM' ? 'planning' : 'dashboard';
      persistSession(found);
      if (found.role === 'TEAM' && found.section && found.section !== 'ALL') {
        filterState.section = found.section;
      } else {
        filterState.section = 'ALL';
      }
      showToast(
        appState.lang === 'fr' ? `Connecté ${firstWordOnly(displayUserLabel(found))}` : `Signed in ${firstWordOnly(displayUserLabel(found))}`,
        'success'
      );
      renderApp();
    }

    function doLogout() {
      activeUser = null;
      persistSession(null);
      currentView = 'dashboard';
      renderApp();
    }

    async function setAccountPasswordByAdmin(userId, nextPassword) {
      if (!isAdminRole()) {
        showToast(
          appState.lang === 'fr'
            ? 'Seul le Bureau des Méthodes peut modifier les mots de passe.'
            : 'Only Bureau des Méthodes can modify passwords.',
          'error'
        );
        return;
      }
      const clean = (nextPassword || '').trim();
      if (!clean) {
        showToast(
          appState.lang === 'fr' ? 'Le mot de passe ne peut pas être vide.' : 'Password cannot be empty.',
          'error'
        );
        return;
      }
      const u = appState.users.find((item) => item.id === userId);
      if (!u) return;
      u.password = clean;
      await commitState({ sync: true });
      showToast(
        appState.lang === 'fr'
          ? `Mot de passe défini pour ${displayUserLabel(u)} (${u.username}).`
          : `Password updated for ${displayUserLabel(u)} (${u.username}).`,
        'success'
      );
    }

    // -------------------------------------------------------------------------
    // WORK ORDER MODAL (ZONE DEFAULTS TO BLANK ON NEW WORK ORDER)
    // -------------------------------------------------------------------------
    function openWorkOrderModal(existing = null, forcedSection = null) {
      const isEdit = Boolean(existing);
      if (!isEdit && !canManageWork()) {
        showToast(
          appState.lang === 'fr'
            ? 'Création d’intervention réservée au Bureau des Méthodes.'
            : 'Creating a new work order is restricted to Bureau des Méthodes.',
          'error'
        );
        return;
      }
      const task = existing
        ? normalizeTaskItem(existing)
        : normalizeTaskItem({
            section:
              forcedSection ||
              (activeUser && activeUser.role === 'TEAM' && activeUser.section !== 'ALL'
                ? activeUser.section
                : filterState.section !== 'ALL'
                ? filterState.section
                : 'MECHANIC'),
            zone: '',
            subJobs: [],
            priority: '',
            status: 'PLANNED',
            progress: 0,
            startDate: todayIsoLocal(),
            endDate: todayIsoLocal()
          });

      if (isEdit && !canEditTask(task)) {
        showToast(
          appState.lang === 'fr'
            ? 'Modification réservée à la section, au Director ou au Bureau des Méthodes.'
            : 'Editing restricted to assigned section, Director, or Bureau des Méthodes.',
          'error'
        );
        return;
      }

      const inp = 'rounded border border-slate-300 bg-white px-1.5 py-1 text-xs';
      const jobRow = (text, d, idx = '') => `
        <tr class="wo-job" data-i="${idx}">
          <td class="p-1"><input data-f="text" type="text" value="${esc(text)}" aria-label="Travail" class="${inp} w-full min-w-[200px]" /></td>
          <td class="p-1"><input data-f="startDate" type="date" value="${esc(d.startDate)}" aria-label="Début" class="${inp}" /></td>
          <td class="p-1"><input data-f="endDate" type="date" value="${esc(d.endDate)}" aria-label="Fin" class="${inp}" /></td>
          <td class="p-1"><input data-f="estHours" type="number" min="0" step="0.5" value="${esc(d.estHours)}" aria-label="Heures" class="${inp} w-16" /></td>
          <td class="p-1"><select data-f="priority" aria-label="Prio" class="${inp}">${['', '1', '2', '3', '4', '5'].map((n) => `<option value="${n}" ${d.priority === n ? 'selected' : ''}>${n || '—'}</option>`).join('')}</select></td>
          <td class="p-1"><select data-f="status" aria-label="Statut" class="${inp}">${WORK_STATUSES.map((st) => `<option value="${st.id}" ${d.status === st.id ? 'selected' : ''}>${esc(appState.lang === 'fr' ? st.fr : st.en)}</option>`).join('')}</select></td>
          <td class="p-1"><input data-f="progress" type="number" min="0" max="100" value="${esc(d.progress)}" aria-label="%" class="${inp} w-16" /></td>
          <td class="p-1"><button type="button" data-job-del aria-label="${esc(msg('deleteItem'))}" class="px-2 py-1 rounded bg-rose-100 text-rose-900 text-xs font-bold">✕</button></td>
        </tr>`;
      const blankJob = buildJobDetails({}, 1)[0];

      showModal(`
        <div class="px-5 py-3.5 bg-slate-900 text-white flex items-center justify-between">
          <div>
            <h3 class="text-sm sm:text-base font-extrabold">${esc(isEdit ? msg('editWorkOrder') : msg('newWorkOrder'))}</h3>
            <p class="text-[11px] text-slate-300">${esc(msg('sectionTitle'))} • ${esc(msg('jobSubtitles'))}</p>
          </div>
          <button type="button" id="wo-x" class="text-slate-300 hover:text-white font-bold px-2 py-0.5 rounded">✕</button>
        </div>

        <form id="wo-form" class="p-5 space-y-3.5 max-h-[82vh] overflow-y-auto">
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <label class="block text-xs font-bold text-slate-700">${esc(msg('sectionTitle'))}
              <select id="wo-section" class="${inp} w-full mt-1 py-2">${appState.sections.map((s) => `<option value="${esc(s.id)}" ${task.section === s.id ? 'selected' : ''}>${esc(s.name)}</option>`).join('')}</select>
            </label>
            <label class="block text-xs font-bold text-slate-700">Zone
              <input id="wo-zone" list="wo-zone-list" type="text" value="${esc(task.zone)}" placeholder="${esc(appState.lang === 'fr' ? 'Laisser vide ou choisir / saisir...' : 'Leave blank or choose / type...')}" autocomplete="off" class="${inp} w-full mt-1 py-2" />
              <datalist id="wo-zone-list">
                ${ZONE_SUGGESTIONS.map((z) => `<option value="${esc(z)}"></option>`).join('')}
              </datalist>
            </label>
            <label class="block text-xs font-bold text-slate-700">Équipe
              <select id="wo-team" class="${inp} w-full mt-1 py-2">${teamOptionsHtml(task.team)}</select>
            </label>
          </div>

          <div class="border border-sky-200 rounded-xl p-2 space-y-2">
            <div class="overflow-x-auto">
              <table class="w-full text-xs">
                <thead><tr class="text-left text-slate-700">${[appState.lang === 'fr' ? 'Travaux / Sous-titres' : 'Jobs / Subtitles', 'Début', 'Fin', 'Heures', 'Prio', 'Statut', '%', 'Actions'].map((h) => `<th class="p-1">${h}</th>`).join('')}</tr></thead>
                <tbody id="wo-jobs">${isEdit ? task.subJobs.map((t, i) => jobRow(t, task.jobDetails[i], i)).join('') : jobRow('', blankJob)}</tbody>
              </table>
            </div>
            <button type="button" id="wo-add-job" class="px-3 py-1.5 rounded-lg bg-sky-100 text-sky-900 text-xs font-bold">${appState.lang === 'fr' ? '+ Ajouter un travail' : '+ Add job'}</button>
            ${!isEdit ? `<label class="flex items-center gap-2 text-xs font-semibold text-slate-800"><input id="wo-row-wise" type="checkbox" /><span>${esc(msg('addRowWiseCheckbox'))}</span></label>` : ''}
          </div>

          <label class="block text-xs font-semibold text-slate-700">Observations
            <input id="wo-obs" type="text" value="${esc(task.observation)}" class="${inp} w-full mt-1 py-2" />
          </label>

          <div class="pt-3 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2">
            ${
              isEdit
                ? `<button type="button" id="wo-del-btn" class="px-3.5 py-2 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs font-bold">${esc(msg('deleteItem'))}</button>`
                : '<div></div>'
            }
            <div class="flex items-center gap-2">
              <button type="button" id="wo-cancel" class="px-4 py-2 rounded-lg border border-slate-300 text-slate-700 hover:bg-slate-50 text-xs sm:text-sm font-semibold">${esc(msg('cancel'))}</button>
              <button type="submit" class="px-5 py-2 rounded-lg bg-sky-600 hover:bg-sky-700 text-white text-xs sm:text-sm font-bold">${esc(msg('saveWorkOrder'))}</button>
            </div>
          </div>
        </form>
      `);

      document.querySelector('#modal-backdrop > div').classList.replace('max-w-2xl', 'max-w-6xl');
      const jobsBody = document.getElementById('wo-jobs');
      const addRow = (text = '', after = null) => {
        const prev = after || jobsBody.lastElementChild;
        const d = { ...blankJob };
        if (prev) ['startDate', 'endDate'].forEach((f) => { d[f] = prev.querySelector(`[data-f="${f}"]`).value; });
        const holder = document.createElement('tbody');
        holder.innerHTML = jobRow(text, d);
        const row = holder.firstElementChild;
        jobsBody.insertBefore(row, after ? after.nextSibling : null);
        return row;
      };
      document.getElementById('wo-add-job').onclick = () => addRow().querySelector('input').focus();
      jobsBody.addEventListener('click', (e) => {
        if (e.target.closest('[data-job-del]') && jobsBody.children.length > 1) e.target.closest('tr').remove();
      });
      jobsBody.addEventListener('keydown', (e) => {
        if (e.key !== 'Enter' || e.target.dataset.f !== 'text') return;
        e.preventDefault();
        addRow('', e.target.closest('tr')).querySelector('input').focus();
      });
      jobsBody.addEventListener('paste', (e) => {
        if (e.target.dataset.f !== 'text') return;
        const lines = splitJobLines(e.clipboardData.getData('text'));
        if (lines.length < 2) return;
        e.preventDefault();
        let row = e.target.closest('tr');
        if (!e.target.value.trim()) e.target.value = lines.shift();
        lines.forEach((line) => { row = addRow(line, row); });
      });

      document.getElementById('wo-x').onclick = hideModal;
      document.getElementById('wo-cancel').onclick = hideModal;

      if (isEdit) {
        document.getElementById('wo-del-btn').onclick = () => {
          hideModal();
          deleteWorkOrderWithConfirm(task.id);
        };
      }

      document.getElementById('wo-form').onsubmit = async (e) => {
        e.preventDefault();
        if (!isEdit && !canManageWork()) {
          showToast(
            appState.lang === 'fr'
              ? 'Création d’intervention réservée au Bureau des Méthodes.'
              : 'Creating a new work order is restricted to Bureau des Méthodes.',
            'error'
          );
          return;
        }
        if (isEdit && !canEditTask(task)) {
          showToast(appState.lang === 'fr' ? 'Modification non autorisée.' : 'Editing not permitted.', 'error');
          return;
        }
        const sectionVal = document.getElementById('wo-section').value;
        const rows = [...jobsBody.querySelectorAll('.wo-job')]
          
          .map((tr) => {
            const f = Object.fromEntries([...tr.querySelectorAll('[data-f]')].map((el) => [el.dataset.f, el.value.trim()]));
            const o = isEdit && tr.dataset.i !== '' ? task.jobDetails[Number(tr.dataset.i)] : null;
            if (o && o.startDate === f.startDate) {
              f.startAt = o.startAt;
              if (o.status === 'COMPLETED' && f.status === 'COMPLETED' && o.endDate === f.endDate) {
                f.endAt = o.endAt;
                f.actualHours = o.actualHours;
              }
            }
            return f;
          })
          .filter((r) => r.text);
        const lines = rows.map((r) => r.text);
        const jobDetails = buildJobDetails({ jobDetails: rows }, rows.length);
        if (lines.length === 0) {
          showToast(
            appState.lang === 'fr'
              ? 'Saisissez au moins une ligne de travail.'
              : 'Enter at least one job line.',
            'error'
          );
          return;
        }

        const codeVal = task.code;
        const equipVal = task.equipment;
        const mechVal = task.mechanic;
        // Keep Zone blank ("") when left empty on creation
        const zoneVal = (document.getElementById('wo-zone').value || '').trim();
        const teamVal = document.getElementById('wo-team').value;
        const obsVal = (document.getElementById('wo-obs').value || '').trim();
        const statusVal = rows.length ? summarizeJobs(jobDetails).status : 'PLANNED';
        const rowWise = !isEdit && Boolean(document.getElementById('wo-row-wise')?.checked);

        const nowIso = new Date().toISOString();
        const actor = activeUser ? activeUser.username : 'system';
        const secName = getSectionObj(sectionVal).name;

        if (isEdit) {
          const idx = appState.tasks.findIndex((x) => x.id === task.id);
          if (idx === -1) return;
          const prev = appState.tasks[idx];
          const histEntry = {
            id: 'H-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
            timestamp: nowIso,
            actor,
            section: sectionVal,
            summary: `Mise à jour ${codeVal} — ${secName} (${lines.length} sous-tâche(s), ${statusVal})`,
            detail: lines.join(' • ')
          };
          appState.tasks[idx] = normalizeTaskItem({
            ...prev,
            code: codeVal,
            section: sectionVal,
            subJobs: lines,
            equipment: equipVal,
            zone: zoneVal,
            team: teamVal,
            mechanic: mechVal,
            jobDetails,
            observation: obsVal,
            updatedAt: nowIso,
            history: [histEntry, ...(prev.history || [])]
          });
        } else if (rowWise && lines.length > 1) {
          const rowTasks = lines.map((lineStr, idxLine) =>
            normalizeTaskItem({
              id: 'SH-WO-' + Date.now() + '-' + idxLine,
              code: `${codeVal}-${idxLine + 1}`,
              section: sectionVal,
              subJobs: [lineStr],
              jobDetails: [jobDetails[idxLine]],
              equipment: equipVal,
              zone: zoneVal,
              team: teamVal,
              mechanic: mechVal,
              observation: obsVal,
              createdAt: nowIso,
              updatedAt: nowIso,
              history: [
                {
                  id: 'H-' + Date.now() + '-' + idxLine,
                  timestamp: nowIso,
                  actor,
                  section: sectionVal,
                  summary: `Création ligne ${codeVal}-${idxLine + 1} — ${secName} : ${lineStr}`,
                  detail: obsVal || lineStr
                }
              ]
            })
          );
          appState.tasks = [...rowTasks, ...appState.tasks];
        } else {
          const created = normalizeTaskItem({
            id: 'SH-WO-' + Date.now(),
            code: codeVal,
            section: sectionVal,
            subJobs: lines,
            equipment: equipVal,
            zone: zoneVal,
            team: teamVal,
            mechanic: mechVal,
            jobDetails,
            observation: obsVal,
            createdAt: nowIso,
            updatedAt: nowIso,
            history: [
              {
                id: 'H-' + Date.now(),
                timestamp: nowIso,
                actor,
                section: sectionVal,
                summary: `Création ${codeVal} — ${secName} (${lines.length} sous-tâche(s))`,
                detail: lines.join(' • ')
              }
            ]
          });
          appState.tasks = [created, ...appState.tasks];
        }

        hideModal();
        await commitState({ sync: true });
        showToast(
          appState.lang === 'fr' ? 'Intervention enregistrée.' : 'Work order saved.',
          'success'
        );
      };
    }

    function deleteWorkOrderWithConfirm(taskId) {
      const target = appState.tasks.find((x) => x.id === taskId);
      if (!target || !canEditTask(target)) {
        showToast(
          appState.lang === 'fr' ? 'Suppression non autorisée.' : 'Delete not permitted.',
          'error'
        );
        return;
      }
      confirmActionModal({
        title: msg('confirmDelete'),
        prompt:
          appState.lang === 'fr'
            ? `Supprimer l’intervention ${target.code} (${getSectionObj(target.section).name}) ?`
            : `Delete work order ${target.code} (${getSectionObj(target.section).name})?`,
        extra: target.subJobs.join(' • '),
        onConfirm: async () => {
          appState.tasks = appState.tasks.filter((x) => x.id !== taskId);
          await commitState({ sync: true });
          showToast(
            appState.lang === 'fr' ? 'Intervention supprimée.' : 'Work order deleted.',
            'success'
          );
        }
      });
    }

    // -------------------------------------------------------------------------
    // FULL MANAGER MAINTENANCE HISTORY DELETION
    // -------------------------------------------------------------------------
    function deleteHistoryEventByAdmin(taskId, historyId) {
      if (!isAdminRole()) {
        showToast(
          appState.lang === 'fr'
            ? 'Seul le Bureau des Méthodes peut supprimer l’historique.'
            : 'Only Bureau des Méthodes can delete maintenance history.',
          'error'
        );
        return;
      }
      const task = appState.tasks.find((t) => t.id === taskId);
      const record = task ? (task.history || []).find((h) => h.id === historyId) : null;
      confirmActionModal({
        title: msg('deleteHistoryRecord'),
        prompt:
          appState.lang === 'fr'
            ? 'Supprimer définitivement cet enregistrement d’historique ?'
            : 'Permanently delete this maintenance history record?',
        extra: record ? `${record.summary} (${record.timestamp})` : historyId,
        onConfirm: async () => {
          const task = appState.tasks.find((t) => t.id === taskId);
          if (task) {
            task.history = (task.history || []).filter((h) => h.id !== historyId);
            task.updatedAt = new Date().toISOString();
          }
          appState.auditLog = (appState.auditLog || []).filter((a) => a.id !== historyId);
          await commitState({ sync: true });
          showToast(
            appState.lang === 'fr' ? 'Enregistrement d’historique supprimé.' : 'History record deleted.',
            'success'
          );
        }
      });
    }

    function deleteAllHistoryByAdmin() {
      if (!isAdminRole()) {
        showToast(
          appState.lang === 'fr' ? 'Accès réservé au Bureau des Méthodes.' : 'Bureau des Méthodes access required.',
          'error'
        );
        return;
      }
      confirmActionModal({
        title: msg('deleteAllHistory'),
        prompt:
          appState.lang === 'fr'
            ? 'Supprimer tous les enregistrements d’historique de maintenance ?'
            : 'Delete all maintenance history records across all work orders?',
        extra:
          appState.lang === 'fr'
            ? 'Les travaux planifiés restent conservés ; seuls les historiques sont supprimés.'
            : 'Planned work orders are kept; only history logs are removed.',
        onConfirm: async () => {
          appState.tasks = appState.tasks.map((t) => ({ ...t, history: [] }));
          appState.auditLog = [];
          await commitState({ sync: true });
          showToast(
            appState.lang === 'fr' ? 'Tout l’historique a été supprimé.' : 'All history deleted.',
            'success'
          );
        }
      });
    }

    // -------------------------------------------------------------------------
    // FILTERING
    // -------------------------------------------------------------------------
    function getActiveFilterCount() {
      let count = 0;
      if (filterState.search && filterState.search.trim()) count += 1;
      if (filterState.section && filterState.section !== 'ALL') count += 1;
      if (filterState.status && filterState.status !== 'ALL') count += 1;
      if (filterState.dateStart) count += 1;
      if (filterState.dateEnd) count += 1;
      return count;
    }

    function getFilteredWorkOrders() {
      return appState.tasks.filter((task) => {
        if (activeUser && activeUser.role === 'TEAM' && task.section !== activeUser.section) return false;
        if (filterState.section !== 'ALL' && task.section !== filterState.section) return false;
        if (filterState.status !== 'ALL' && !task.jobDetails.some((j) => j.status === filterState.status)) return false;
        if (filterState.dateStart && task.endDate && task.endDate < filterState.dateStart) return false;
        if (filterState.dateEnd && task.startDate && task.startDate > filterState.dateEnd) return false;
        if (filterState.search && filterState.search.trim()) {
          const q = filterState.search.trim().toLowerCase();
          const sec = getSectionObj(task.section);
          const blob = [
            task.code,
            task.section,
            sec.name,
            sec.code,
            ...(task.subJobs || []),
            task.equipment,
            task.zone,
            task.team,
            task.mechanic,
            task.observation
          ]
            .join(' ')
            .toLowerCase();
          if (!blob.includes(q)) return false;
        }
        return true;
      });
    }

    // -------------------------------------------------------------------------
    // RENDERERS
    // -------------------------------------------------------------------------
    function renderLoginView() {
      document.getElementById('app-root').innerHTML = `
        <div class="min-h-screen bg-gradient-to-br from-slate-900 via-slate-800 to-sky-950 flex items-center justify-center p-4">
          <div class="w-full max-w-md bg-white rounded-2xl shadow-2xl border border-slate-200 overflow-hidden">
            <div class="px-6 py-4 bg-white flex justify-center">
              <img src="${LOGO_SRC}" alt="Univers Acier" width="295" height="74" class="max-w-full h-auto" />
            </div>
            <div class="px-6 py-5 bg-slate-900 text-white flex items-start justify-between gap-2">
              <div>
                <div class="inline-block px-2.5 py-0.5 rounded-full bg-sky-500/20 text-sky-300 text-[11px] font-extrabold uppercase tracking-wider mb-1">
                  ${esc(msg('brand'))}
                </div>
                <h1 class="text-lg font-extrabold">${esc(msg('loginTitle'))}</h1>
                <p class="text-xs text-slate-300 mt-0.5">${esc(msg('loginSub'))}</p>
              </div>
              <button type="button" id="login-lang-btn" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-bold border border-slate-700">
                ${appState.lang === 'fr' ? 'EN' : 'FR'}
              </button>
            </div>

            <form id="login-form" class="p-6 space-y-4">
              <div>
                <label for="login-quick-select" class="block text-xs font-bold text-slate-700 uppercase mb-1">${esc(msg('accountLabel'))}</label>
                <select id="login-quick-select" class="w-full rounded-lg border border-slate-300 px-3 py-2 text-xs sm:text-sm bg-white outline-none focus:ring-2 focus:ring-sky-500">
                  ${appState.users.map((u) => `<option value="${esc(u.username)}">${esc(firstWordOnly(displayUserLabel(u)))}</option>`).join('')}
                </select>
                <div id="login-user-display" class="mt-2 px-3 py-2 rounded-lg bg-slate-100 border border-slate-200 text-xs font-semibold text-slate-700 select-none">${esc(firstWordOnly(displayUserLabel(appState.users[0])) || 'Manager')}</div>
              </div>

              <div>
                <label for="login-pass-input" class="block text-xs font-bold text-slate-700 uppercase mb-1">${esc(msg('passwordLabel'))}</label>
                <input id="login-pass-input" type="password" placeholder="••••••••" class="w-full rounded-lg border border-slate-300 px-3 py-2 text-xs sm:text-sm outline-none focus:ring-2 focus:ring-sky-500" autocomplete="current-password" />
              </div>

              <div class="rounded-lg bg-slate-50 border border-slate-200 px-3 py-2 text-[11px] text-slate-600">
                ${esc(msg('adminPasswordPolicy'))}
              </div>

              <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-sky-600 hover:bg-sky-700 text-white font-bold text-sm shadow-md">
                ${esc(msg('signIn'))}
              </button>
            </form>
          </div>
        </div>
      `;

      document.documentElement.lang = appState.lang;
      translateTree(document.body);
      document.getElementById('login-lang-btn').onclick = async () => {
        appState.lang = appState.lang === 'fr' ? 'en' : 'fr';
        await commitState();
      };
      const qSel = document.getElementById('login-quick-select');
      const uDisp = document.getElementById('login-user-display');
      qSel.onchange = () => {
        if (uDisp) {
          const picked = appState.users.find((x) => x.username === qSel.value);
          uDisp.textContent = firstWordOnly(displayUserLabel(picked) || qSel.value);
        }
      };
      document.getElementById('login-form').onsubmit = async (e) => {
        e.preventDefault();
        await doLogin(qSel.value, document.getElementById('login-pass-input').value);
      };
    }

    function renderHeaderAndNav() {
      const tabs = [
        ...(isSupervisorOrAdmin() ? [{ id: 'dashboard', label: msg('navDashboard') }] : []),
        { id: 'planning', label: msg('navPlanning') },
        ...(isAdminRole() ? [
          { id: 'history', label: msg('navHistory') },
          { id: 'reports', label: msg('navReports') },
          { id: 'settings', label: msg('navSettings') }
        ] : [])
      ];

      return `
        <header class="bg-slate-900 text-white shadow-md sticky top-0 z-30 no-print">
          <div class="max-w-full mx-auto px-3 sm:px-4 py-2 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2 min-w-0">
              <img src="${LOGO_SRC}" alt="Univers Acier" width="295" height="74" class="h-10 w-auto rounded bg-white shrink-0" />
              <div class="min-w-0">
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="font-extrabold text-sm truncate">${esc(msg('brand'))}</span>
                  <span class="px-2 py-0.5 rounded-full text-[10px] font-bold uppercase ${isAdminRole() ? 'bg-amber-400/20 text-amber-300 border border-amber-400/40' : 'bg-sky-400/20 text-sky-200 border border-sky-400/30'}">
                    ${esc(displayUserLabel(activeUser))}
                  </span>
                </div>
                <p class="text-[10.5px] text-slate-400 truncate">${esc(msg('brandSub'))}</p>
              </div>
            </div>

            <div class="flex items-center gap-1.5 flex-wrap">
              ${
                canManageWork()
                  ? `<button type="button" id="top-new-wo" class="px-2.5 py-1.5 rounded-lg bg-sky-600 hover:bg-sky-500 text-white text-xs font-bold">
                      ${esc(msg('newWorkOrder'))}
                    </button>`
                  : ''
              }
              <button type="button" id="top-lang-btn" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-bold border border-slate-700">
                ${appState.lang === 'fr' ? 'EN' : 'FR'}
              </button>
              <button type="button" id="top-logout-btn" class="px-2.5 py-1.5 rounded-lg bg-rose-950/70 hover:bg-rose-900 text-rose-200 text-xs font-semibold border border-rose-800/60">
                ${esc(msg('signOut'))}
              </button>
            </div>
          </div>

          <div class="bg-slate-950/75 border-t border-slate-800 px-3 sm:px-4 overflow-x-auto">
            <div class="flex items-center gap-1 min-w-max">
              ${tabs
                .map(
                  (tb) => `
                  <button type="button" data-nav-tab="${tb.id}" class="nav-tab-item px-2.5 py-1.5 text-xs font-semibold border-b-2 transition whitespace-nowrap ${
                    currentView === tb.id
                      ? 'border-sky-400 text-sky-300 bg-slate-900/60'
                      : 'border-transparent text-slate-400 hover:text-slate-200 hover:bg-slate-900/30'
                  }">
                    ${esc(tb.label)}
                  </button>
                `
                )
                .join('')}
            </div>
          </div>
        </header>
      `;
    }

    function renderFilterControls() {
      const langFr = appState.lang === 'fr';
      const activeCount = getActiveFilterCount();
      const hasSearch = Boolean(filterState.search && filterState.search.trim());
      const teamRestricted = Boolean(activeUser && activeUser.role === 'TEAM' && activeUser.section && activeUser.section !== 'ALL');

      return `
        <div class="bg-white rounded-lg border border-slate-200 p-2 space-y-1.5 no-print">
          <div class="flex flex-wrap items-center gap-1.5">
            <div class="relative flex-1 min-w-[180px] flex items-center">
              <input id="f-search" type="text" value="${esc(filterState.search)}" placeholder="${esc(langFr ? 'Rechercher section, travail, zone, équipe...' : 'Search section, job, zone, team...')}" class="w-full rounded-md border border-slate-300 ${hasSearch ? 'pl-2.5 pr-7' : 'px-2.5'} py-1 text-xs outline-none focus:ring-2 focus:ring-sky-500" />
              ${
                hasSearch
                  ? `<button type="button" id="f-search-clear" title="${esc(langFr ? 'Effacer la recherche' : 'Clear search')}" aria-label="${esc(langFr ? 'Effacer la recherche' : 'Clear search')}" class="absolute right-1.5 text-slate-400 hover:text-slate-700 text-xs font-bold px-1">✕</button>`
                  : ''
              }
            </div>
            <select id="f-section" aria-label="${esc(langFr ? 'Filtrer par section' : 'Filter by section')}" ${teamRestricted ? 'disabled' : ''} class="rounded-md border border-slate-300 px-2 py-1 text-xs bg-white disabled:bg-slate-100 disabled:text-slate-600">
              <option value="ALL" ${filterState.section === 'ALL' ? 'selected' : ''}>${esc(langFr ? 'Toutes Sections' : 'All Sections')}</option>
              ${appState.sections.map((s) => `<option value="${esc(s.id)}" ${filterState.section === s.id ? 'selected' : ''}>${esc(s.name)}</option>`).join('')}
            </select>
            <select id="f-status" aria-label="${esc(langFr ? 'Filtrer par statut' : 'Filter by status')}" class="rounded-md border border-slate-300 px-2 py-1 text-xs bg-white">
              <option value="ALL" ${filterState.status === 'ALL' ? 'selected' : ''}>${esc(langFr ? 'Tous Statuts' : 'All Statuses')}</option>
              ${WORK_STATUSES.map((w) => `<option value="${esc(w.id)}" ${filterState.status === w.id ? 'selected' : ''}>${esc(langFr ? w.fr : w.en)}</option>`).join('')}
            </select>
            <div class="flex items-center gap-1 text-[11px] text-slate-600">
              <span>${langFr ? 'Du' : 'From'}</span>
              <input id="f-start" type="date" aria-label="${esc(langFr ? 'Date début' : 'Start date')}" value="${esc(filterState.dateStart)}" class="rounded-md border border-slate-300 px-1.5 py-0.5 text-xs" />
              <span>${langFr ? 'Au' : 'To'}</span>
              <input id="f-end" type="date" aria-label="${esc(langFr ? 'Date fin' : 'End date')}" value="${esc(filterState.dateEnd)}" class="rounded-md border border-slate-300 px-1.5 py-0.5 text-xs" />
            </div>
            <button type="button" id="f-clear" class="px-2 py-1 rounded-md border ${activeCount > 0 ? 'border-sky-300 bg-sky-50 text-sky-900 hover:bg-sky-100' : 'border-slate-300 text-slate-700 hover:bg-slate-50'} text-xs font-semibold flex items-center gap-1">
              <span>${langFr ? 'Réinitialiser' : 'Reset'}</span>
              ${activeCount > 0 ? `<span class="px-1.5 rounded-full bg-sky-600 text-white text-[10px] font-extrabold">${activeCount}</span>` : ''}
            </button>
          </div>
          ${
            activeCount > 0
              ? `<div class="flex flex-wrap items-center justify-between gap-2 pt-1 border-t border-slate-100 text-[11px] text-slate-600">
                  <div class="flex flex-wrap items-center gap-1.5">
                    <span class="px-2 py-0.5 rounded-full bg-sky-100 text-sky-900 font-bold">${activeCount} ${langFr ? (activeCount > 1 ? 'filtres actifs' : 'filtre actif') : (activeCount > 1 ? 'active filters' : 'active filter')}</span>
                    ${hasSearch ? `<span class="px-2 py-0.5 rounded bg-slate-100 text-slate-700 font-medium">“${esc(filterState.search.trim())}”</span>` : ''}
                    ${filterState.section !== 'ALL' ? `<span class="px-2 py-0.5 rounded bg-slate-100 text-slate-700 font-medium">${esc(getSectionObj(filterState.section).name)}</span>` : ''}
                    ${filterState.status !== 'ALL' ? `<span class="px-2 py-0.5 rounded bg-slate-100 text-slate-700 font-medium">${esc(langFr ? getStatusObj(filterState.status).fr : getStatusObj(filterState.status).en)}</span>` : ''}
                    ${(filterState.dateStart || filterState.dateEnd) ? `<span class="px-2 py-0.5 rounded bg-slate-100 text-slate-700 font-medium">${esc(filterState.dateStart || '…')} → ${esc(filterState.dateEnd || '…')}</span>` : ''}
                  </div>
                  <button type="button" id="f-clear-inline" class="font-bold text-sky-700 hover:text-sky-900">${langFr ? 'Tout effacer' : 'Clear all'}</button>
                </div>`
              : ''
          }
        </div>
      `;
    }

    function getScheduleJobRows(tasks) {
      const rows = [];
      (tasks || []).forEach((task) => {
        const sec = getSectionObj(task.section);
        (task.subJobs || []).forEach((job, i) => {
          const d = (task.jobDetails && task.jobDetails[i]) || {};
          const status = d.status || task.status || 'PLANNED';
          const progress =
            status === 'COMPLETED'
              ? 100
              : Math.max(0, Math.min(100, Number(d.progress) || 0));
          if (filterState.status !== 'ALL' && status !== filterState.status) return;
          rows.push({
            task,
            sec,
            job,
            index: i,
            status,
            progress,
            startDate: d.startDate || task.startDate || '',
            endDate: d.endDate || task.endDate || '',
            estHours: d.estHours !== undefined && d.estHours !== '' ? Number(d.estHours) : ''
          });
        });
      });
      return rows;
    }

    function renderDashboardView() {
      const list = getFilteredWorkOrders();
      const jobRows = getScheduleJobRows(list);
      const total = jobRows.length;
      const inProg = jobRows.filter((x) => x.status === 'IN_PROGRESS').length;
      const waitParts = jobRows.filter((x) => x.status === 'WAITING_PARTS').length;
      const done = jobRows.filter((x) => x.status === 'COMPLETED').length;
      const avg =
        total > 0
          ? Math.round(jobRows.reduce((s, x) => s + x.progress, 0) / total)
          : 0;

      const sectionStats = appState.sections.map((sec) => {
        const secJobs = jobRows.filter((j) => j.task.section === sec.id);
        const avgSec =
          secJobs.length > 0
            ? Math.round(secJobs.reduce((acc, j) => acc + j.progress, 0) / secJobs.length)
            : 0;
        const items = list.filter((t) => t.section === sec.id);
        return { sec, count: secJobs.length, avgSec, items };
      });
      const maxCount = Math.max(1, ...sectionStats.map((x) => x.count));

      return `
        <div class="space-y-3">
          ${renderFilterControls()}

          <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-2">
            <div class="bg-white rounded-lg border border-slate-200 p-3">
              <div class="text-[10.5px] font-bold text-slate-500 uppercase">Total Travaux</div>
              <div class="text-xl font-extrabold text-slate-900 mt-0.5">${total}</div>
            </div>
            <div class="bg-white rounded-lg border border-slate-200 p-3">
              <div class="text-[10.5px] font-bold text-blue-700 uppercase">En cours</div>
              <div class="text-xl font-extrabold text-blue-800 mt-0.5">${inProg}</div>
            </div>
            <div class="bg-white rounded-lg border border-slate-200 p-3">
              <div class="text-[10.5px] font-bold text-amber-700 uppercase">Attente pièces</div>
              <div class="text-xl font-extrabold text-amber-800 mt-0.5">${waitParts}</div>
            </div>
            <div class="bg-white rounded-lg border border-slate-200 p-3">
              <div class="text-[10.5px] font-bold text-emerald-700 uppercase">Terminés</div>
              <div class="text-xl font-extrabold text-emerald-800 mt-0.5">${done}</div>
            </div>
            <div class="bg-white rounded-lg border border-slate-200 p-3">
              <div class="text-[10.5px] font-bold text-sky-700 uppercase">Avancement Moy.</div>
              <div class="text-xl font-extrabold text-sky-900 mt-0.5">${avg}%</div>
            </div>
          </div>

          <div class="bg-white rounded-lg border border-slate-200 p-3.5">
            <h2 class="text-xs sm:text-sm font-extrabold text-slate-900 mb-2.5">Charge & Avancement par Section de Maintenance (Titre)</h2>
            <div class="space-y-2">
              ${sectionStats
                .map(({ sec, count, avgSec }) => {
                  const pctWidth = Math.round((count / maxCount) * 100);
                  return `
                    <div class="space-y-0.5">
                      <div class="flex items-center justify-between text-xs">
                        <span class="font-bold text-slate-900">${esc(sec.name)}</span>
                        <span class="text-slate-600 font-semibold">${count} ${appState.lang === 'en' ? 'job(s) • Avg.' : 'travail(aux) • Moy.'} ${avgSec}%</span>
                      </div>
                      <div class="w-full h-2 rounded-full bg-slate-100 overflow-hidden">
                        <div class="h-2 rounded-full bg-sky-600" style="width: ${pctWidth}%"></div>
                      </div>
                    </div>
                  `;
                })
                .join('')}
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-3">
            ${sectionStats
              .map(({ sec, items, avgSec }) => `
                <div class="bg-white rounded-lg border border-slate-200 p-3.5 flex flex-col justify-between gap-2.5">
                  <div>
                    <div class="flex items-center justify-between gap-2 mb-2">
                      <span class="px-2 py-0.5 rounded border text-xs font-extrabold ${esc(sec.color)}">${esc(sec.name)}</span>
                      <span class="text-xs font-bold text-slate-700">${items.length} • ${avgSec}%</span>
                    </div>
                    ${
                      items.length === 0
                        ? `<p class="text-xs text-slate-400 italic">Aucun travail planifié.</p>`
                        : `<div class="space-y-1.5 max-h-40 overflow-y-auto">
                            ${items
                              .map(
                                (it) => `
                                <div class="p-2 rounded bg-slate-50 border border-slate-200/80 text-xs">
                                  <div class="flex items-center justify-between font-bold text-slate-900">
                                    <span>${esc(sec.name)} (${esc(it.code)})</span>
                                    <span class="text-sky-700">${it.progress}%</span>
                                  </div>
                                  <ul data-user class="job-subtitle-list text-slate-700 mt-1">
                                    ${it.subJobs.map((sj) => `<li>${esc(sj)}</li>`).join('')}
                                  </ul>
                                </div>
                              `
                              )
                              .join('')}
                          </div>`
                    }
                  </div>
                  <div class="pt-1.5 border-t border-slate-100 flex items-center justify-between text-xs">
                    ${canManageWork() ? `<button type="button" data-add-sec="${esc(sec.id)}" class="font-bold text-sky-700 hover:text-sky-900">+ Ajouter</button>` : '<span></span>'}
                    <button type="button" data-go-plan-sec="${esc(sec.id)}" class="font-semibold text-slate-600 hover:text-slate-900">Planning →</button>
                  </div>
                </div>
              `)
              .join('')}
          </div>
        </div>
      `;
    }

    function groupByZone(tasks) {
      const groups = new Map();
      tasks.forEach((t) => {
        const zone = String(t.zone || '').trim();
        if (!groups.has(zone)) groups.set(zone, []);
        groups.get(zone).push(t);
      });
      return [...groups];
    }

    function getDayFillClass(status) {
      if (!status || status === 'PLANNED') return '';
      if (status === 'COMPLETED') return 'day-box-badge day-box-done';
      if (status === 'WAITING_PARTS') return 'day-box-badge day-box-blocked';
      if (status === 'ON_HOLD') return 'day-box-badge day-box-hold';
      return 'day-box-badge day-box-active';
    }

    // PLANNING DES TRAVAUX DE LA MAINTENANCE DU LAMINOIR SH-ARRET
    // Splits each day across the schedule span with vertical two-line headers
    // ("DayName\nDD-MM-YYYY") and fills cell color from start date through end date.
    const REQUESTED_PLANNING_ROWS = [
      { sectionId: 'SOUDEUR', label: '1. Equip soudeur' },
      { sectionId: 'MECHANIC', label: '1. Equip Mechanic' },
      { sectionId: 'HYD', label: '2. Equip Hyd' },
      { sectionId: 'PRODUCTION', label: '3. Equip Production' },
      { sectionId: 'EMBALLAGE', label: '4. Equip Emballage' },
      { sectionId: 'FOUR', label: '5. Equip Four' },
      { sectionId: 'MONOBLOC', label: '6. Equip Monobloc' },
      { sectionId: 'GUIDES', label: '7. Equip Guides' },
      { sectionId: 'ELECTRIC', label: '8. Equip Electric' }
    ];

    function getPlanningSectionRank(sectionId) {
      const idx = REQUESTED_PLANNING_ROWS.findIndex((r) => r.sectionId === sectionId);
      return idx === -1 ? 999 : idx;
    }

    function deleteBulkPlanningRows() {
      if (!canManageWork()) {
        showToast(
          appState.lang === 'fr'
            ? 'Suppression groupée non autorisée.'
            : 'Bulk delete not permitted.',
          'error'
        );
        return;
      }
      const items = [...selectedPlanKeys]
        .map((key) => {
          const [taskId, idxStr] = key.split('::');
          const task = appState.tasks.find((t) => t.id === taskId);
          const idx = Number(idxStr);
          if (!task || !canEditTask(task) || Number.isNaN(idx) || idx < 0 || idx >= task.subJobs.length) return null;
          return { key, task, idx, label: task.subJobs[idx] };
        })
        .filter(Boolean);
      if (items.length === 0) return;

      const fr = appState.lang === 'fr';
      confirmActionModal({
        title: fr ? `Supprimer la sélection (${items.length})` : `Delete Selected (${items.length})`,
        prompt: fr
          ? `Supprimer définitivement ${items.length} ligne(s) sélectionnée(s) du planning ?`
          : `Permanently delete ${items.length} selected row(s) from the schedule?`,
        extra: items.map((x) => x.label).slice(0, 6).join(' • '),
        onConfirm: async () => {
          const byTask = new Map();
          items.forEach(({ task, idx }) => {
            if (!byTask.has(task.id)) byTask.set(task.id, new Set());
            byTask.get(task.id).add(idx);
          });
          const tasksToRemove = new Set();
          byTask.forEach((idxSet, taskId) => {
            const task = appState.tasks.find((t) => t.id === taskId);
            if (!task) return;
            const remainingJobs = [];
            const remainingDetails = [];
            task.subJobs.forEach((sj, i) => {
              if (!idxSet.has(i)) {
                remainingJobs.push(sj);
                if (Array.isArray(task.jobDetails) && task.jobDetails[i]) {
                  remainingDetails.push(task.jobDetails[i]);
                }
              }
            });
            if (remainingJobs.length === 0) {
              tasksToRemove.add(taskId);
            } else {
              task.subJobs = remainingJobs;
              task.jobDetails = remainingDetails;
              if (task.jobDetails.length > 0) {
                Object.assign(task, summarizeJobs(task.jobDetails));
              }
              task.updatedAt = new Date().toISOString();
            }
          });
          if (tasksToRemove.size > 0) {
            appState.tasks = appState.tasks.filter((t) => !tasksToRemove.has(t.id));
          }
          selectedPlanKeys.clear();
          await commitState({ sync: true });
          showToast(
            fr ? `${items.length} ligne(s) supprimée(s).` : `${items.length} row(s) deleted.`,
            'success'
          );
        }
      });
    }

    function renderPlanningView() {
      const list = [...getFilteredWorkOrders()].sort(
        (a, b) => getPlanningSectionRank(a.section) - getPlanningSectionRank(b.section)
      );
      const daySpan = buildScheduleDaySpan(list);
      const lang = appState.lang === 'en' ? 'en' : 'fr';
      const canBulkDelPlan = canManageWork();

      const visiblePlanKeys = [];
      const rowCount = list.reduce((sum, task) => {
        const matching = task.subJobs
          .map((job, i) => ({ job, i, d: task.jobDetails[i] }))
          .filter(({ d }) => filterState.status === 'ALL' || d.status === filterState.status);
        matching.forEach(({ i }) => {
          if (canEditTask(task)) visiblePlanKeys.push(`${task.id}::${i}`);
        });
        return sum + matching.length;
      }, 0);

      const selectedPlanCount = visiblePlanKeys.filter((k) => selectedPlanKeys.has(k)).length;
      const allPlanSelected = visiblePlanKeys.length > 0 && selectedPlanCount === visiblePlanKeys.length;

      const showActions = activeUser.role === 'TEAM' || canManageWork();
      const baseColCount = (canBulkDelPlan ? 1 : 0) + (showActions ? 7 : 6) + daySpan.length;

      return `
        <div class="space-y-1.5">
          ${renderFilterControls()}
          <div class="bg-white border border-slate-300 rounded-md overflow-hidden planning-tight-box">
            <div class="bg-slate-900 text-white px-2.5 py-1.5 flex flex-wrap items-center justify-between gap-2">
              <h2 class="text-xs font-extrabold tracking-wide uppercase">
                PLANNING DES TRAVAUX DE LA MAINTENANCE DU LAMINOIR SH-ARRET
              </h2>
              <div class="flex items-center gap-2 no-print">
                ${
                  canBulkDelPlan && selectedPlanCount > 0
                    ? `<button type="button" id="btn-bulk-del-plan" class="px-2 py-0.5 rounded bg-rose-600 hover:bg-rose-500 text-white text-[10px] font-bold">
                        ${lang === 'en' ? `Delete Selected (${selectedPlanCount})` : `Supprimer sélection (${selectedPlanCount})`}
                      </button>`
                    : ''
                }
                <span class="text-[10.5px] text-slate-300 font-semibold">${rowCount} ${lang === 'en' ? 'row(s)' : 'ligne(s)'} • ${daySpan.length} ${lang === 'en' ? 'day(s)' : 'jour(s)'}</span>
              </div>
            </div>
            <div class="overflow-x-auto w-full">
              <table class="sh-planning-table">
                <thead>
                  <tr>
                    ${canBulkDelPlan ? `<th class="w-7 text-center no-print"><input type="checkbox" id="plan-select-all" aria-label="${lang === 'en' ? 'Select all rows' : 'Tout sélectionner'}" ${allPlanSelected ? 'checked' : ''} /></th>` : ''}
                    <th class="w-28">Section</th>
                    <th class="min-w-[180px]">Travaux</th>
                    <th class="w-28">Équipe</th>
                    ${daySpan
                      .map((dayIso) => {
                        const dayName = getDayName(dayIso, lang);
                        const dateFormatted = formatDdMmYyyy(dayIso);
                        return `<th class="day-col-hdr" title="${esc(dayIso)}">${esc(dayName)}
${esc(dateFormatted)}</th>`;
                      })
                      .join('')}
                    <th class="w-12 text-right">Heures</th>
                    <th class="w-10 text-center">Prio</th>
                    <th class="w-20">Statut</th>
                    <th class="w-11 text-right">%</th>
                    ${showActions ? '<th class="w-20 no-print">Actions</th>' : ''}
                  </tr>
                </thead>
                <tbody>
                  ${
                    rowCount === 0
                      ? `<tr><td colspan="${baseColCount + 1}" class="text-center text-slate-500 py-3">Aucune intervention.</td></tr>`
                      : groupByZone(list)
                          .map(([zone, zoneTasks]) => {
                            const zoneRows = zoneTasks
                              .map((task) => {
                                const sec = getSectionObj(task.section);
                                const editable = canEditTask(task);
                                const shown = task.subJobs
                                  .map((job, i) => ({ job, i, d: task.jobDetails[i] }))
                                  .filter(({ d }) => filterState.status === 'ALL' || d.status === filterState.status);

                                return shown
                                  .map(({ job, i, d }, n) => {
                                    const st = getStatusObj(d.status);
                                    const span = `rowspan="${shown.length}"`;
                                    const fillClass = getDayFillClass(d.status);
                                    const rowKey = `${task.id}::${i}`;
                                    const isChecked = selectedPlanKeys.has(rowKey);

                                    return `
                                      <tr>
                                        ${
                                          canBulkDelPlan
                                            ? `<td class="text-center no-print">${
                                                editable
                                                  ? `<input type="checkbox" data-plan-sel="${esc(rowKey)}" aria-label="${esc(job)}" ${isChecked ? 'checked' : ''} />`
                                                  : ''
                                              }</td>`
                                            : ''
                                        }
                                        ${n === 0 ? `<td ${span} class="font-extrabold text-slate-900">${esc(sec.name)}</td>` : ''}
                                        <td data-user>${esc(job)}</td>
                                        ${n === 0 ? `<td ${span}><select data-team-wo="${esc(task.id)}" class="team-select" aria-label="Équipe" ${editable ? '' : 'disabled'}>${teamOptionsHtml(task.team)}</select></td>` : ''}
                                        ${daySpan
                                          .map((dayIso) => {
                                            const active =
                                              d.status &&
                                              d.status !== 'PLANNED' &&
                                              isDayWithinJobRange(dayIso, d.startDate, d.endDate);
                                            const isStart = dayIso === (d.startDate || d.endDate);
                                            const isEnd = dayIso === (d.endDate || d.startDate);
                                            const marker = active
                                              ? (isStart && isEnd ? '■' : isStart ? '▶' : isEnd ? '◀' : '•')
                                              : '';
                                            return `<td class="day-span-cell" title="${esc(getDayName(dayIso, lang))} ${esc(formatDdMmYyyy(dayIso))}">${
                                              active ? `<span class="${fillClass}">${marker}</span>` : ''
                                            }</td>`;
                                          })
                                          .join('')}
                                        <td class="whitespace-nowrap text-right">${
                                          d.status === 'COMPLETED' && d.actualHours !== '' && d.actualHours !== undefined
                                            ? Number(d.actualHours).toFixed(2)
                                            : d.estHours !== ''
                                            ? esc(d.estHours)
                                            : '—'
                                        }</td>
                                        <td class="text-center font-semibold">${esc(d.priority)}</td>
                                        <td><span class="inline-block px-1 py-0.5 rounded border text-[9px] font-bold whitespace-nowrap ${st.badge}">${esc(lang === 'fr' ? st.fr : st.en)}</span></td>
                                        <td class="font-bold text-right">${d.progress}%</td>
                                        ${showActions ? `<td class="no-print whitespace-nowrap">
                                          <div class="flex items-center gap-1">
                                            ${
                                              canRunJobActions(task)
                                                ? `${
                                                    d.status !== 'IN_PROGRESS' && d.status !== 'COMPLETED'
                                                      ? `<button type="button" data-job-action="START_WORK" data-job-task="${esc(task.id)}" data-job-index="${i}" class="px-1.5 py-0.5 rounded bg-blue-600 text-white text-[9px] font-bold">${lang === 'fr' ? 'DÉMARRER' : 'START'}</button>`
                                                      : ''
                                                  }${
                                                    d.status !== 'COMPLETED'
                                                      ? `<button type="button" data-job-action="FINISH_WORK" data-job-task="${esc(task.id)}" data-job-index="${i}" class="px-1.5 py-0.5 rounded bg-emerald-600 text-white text-[9px] font-bold">${lang === 'fr' ? 'TERMINER' : 'FINISH'}</button>`
                                                      : ''
                                                  }`
                                                : ''
                                            }
                                            ${
                                              canApplyHoldOrWaitingParts(task)
                                                ? `<select data-hold-parts-task="${esc(task.id)}" data-hold-parts-index="${i}" data-start-active="${canRunJobActions(task) && d.status !== 'IN_PROGRESS' && d.status !== 'COMPLETED' ? '1' : '0'}" aria-label="${lang === 'fr' ? 'Statut On Hold / Waiting for Parts' : 'On Hold / Waiting for Parts status'}" class="rounded border border-slate-300 bg-white px-1 py-0.5 text-[9px] font-bold text-slate-800">
                                                    <option value="" ${(!isAdminRole() && d.status === 'PLANNED') || !d.status ? 'selected' : ''}>-</option>
                                                    <option value="ON_HOLD" ${d.status === 'ON_HOLD' ? 'selected' : ''}>${lang === 'fr' ? 'En attente / Hold' : 'On Hold'}</option>
                                                    <option value="WAITING_PARTS" ${d.status === 'WAITING_PARTS' ? 'selected' : ''}>${lang === 'fr' ? 'Attente pièces' : 'Waiting for Parts'}</option>
                                                  </select>`
                                                : ''
                                            }
                                            ${
                                              editable
                                                ? `<button type="button" data-edit-wo="${esc(task.id)}" class="px-1.5 py-0.5 rounded bg-sky-100 text-sky-900 text-xs font-bold" title="${lang === 'fr' ? 'Modifier' : 'Edit'}" aria-label="${lang === 'fr' ? 'Modifier' : 'Edit'}">✎</button>
                                                   <button type="button" data-del-job="${i}" data-job-task="${esc(task.id)}" aria-label="${esc(msg('deleteItem'))}" class="px-1.5 py-0.5 rounded bg-rose-100 text-rose-900 text-[9px] font-bold">✕</button>`
                                                : ''
                                            }
                                            ${!canRunJobActions(task) && !canApplyHoldOrWaitingParts(task) && !editable ? '—' : ''}
                                          </div>
                                        </td>` : ''}
                                      </tr>
                                    `;
                                  })
                                  .join('');
                              })
                              .join('');
                            const zoneLabel = zone ? `Zone : ${zone}` : 'Zone : —';
                            return zoneRows
                              ? `<tr class="zone-row"><td colspan="${baseColCount + 1}">${esc(zoneLabel)}</td></tr>` + zoneRows
                              : '';
                          })
                          .join('')
                  }
                </tbody>
              </table>
            </div>
          </div>
        </div>
      `;
    }

    async function runJobStartFinish(taskId, jobIndex, action) {
      const task = appState.tasks.find((t) => t.id === taskId);
      if (!canRunJobActions(task)) {
        showToast(appState.lang === 'fr' ? 'Action non autorisée pour cette section.' : 'Action not allowed for this section.', 'error');
        return;
      }
      const d = task.jobDetails[jobIndex];
      if (!d) return;
      const now = new Date().toISOString();
      const today = todayIsoLocal();
      if (action === 'START_WORK') {
        d.status = 'IN_PROGRESS';
        d.startDate = today;
        d.startAt = now;
        d.endDate = d.endDate && d.endDate > today ? d.endDate : today;
        d.endAt = '';
        d.actualHours = '';
        d.progress = Math.max(15, Number(d.progress) || 15);
      } else {
        d.status = 'COMPLETED';
        d.startDate = d.startDate && d.startDate < today ? d.startDate : today;
        d.endDate = today;
        d.endAt = now;
        d.progress = 100;
        const started = d.startAt ? new Date(d.startAt).getTime() : (d.startDate ? new Date(`${d.startDate}T00:00:00`).getTime() : NaN);
        d.actualHours = Number.isFinite(started) ? Math.max(0, (new Date(now).getTime() - started) / 3600000) : '';
      }
      const nextSt = getStatusObj(d.status);
      const stLabel = appState.lang === 'fr' ? nextSt.fr : nextSt.en;
      const summary = action === 'START_WORK' ? 'START WORK' : 'FINISH WORK';
      task.history = [
        {
          id: 'H-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
          timestamp: now,
          actor: activeUser.username,
          section: task.section,
          summary: `${summary} (${stLabel}) — ${task.subJobs[jobIndex]}`,
          detail: `${d.startDate || ''} → ${d.endDate || ''} • ${stLabel}${d.actualHours !== '' ? ` (${Number(d.actualHours).toFixed(2)} h)` : ''}`
        },
        ...(task.history || [])
      ];
      task.updatedAt = now;
      Object.assign(task, summarizeJobs(task.jobDetails));
      await commitState({ sync: true });
      showToast(
        appState.lang === 'fr' ? `Statut mis à jour : ${stLabel}` : `Status updated: ${stLabel}`,
        'success'
      );
    }

    async function applyHoldOrWaitingPartsStatus(taskId, jobIndex, selectedVal, startActive = false) {
      if (!['', 'ON_HOLD', 'WAITING_PARTS'].includes(selectedVal)) return;
      const normalizedStatus = selectedVal === '' ? 'PLANNED' : selectedVal;
      const task = appState.tasks.find((t) => t.id === taskId);
      if (!canApplyHoldOrWaitingParts(task)) {
        showToast(
          appState.lang === 'fr'
            ? 'Accès non autorisé pour modifier ce statut.'
            : 'Not permitted to update this status.',
          'error'
        );
        return;
      }
      const d = task.jobDetails[jobIndex];
      if (!d) return;
      const now = new Date().toISOString();
      const today = todayIsoLocal();
      d.status = normalizedStatus;
      if (normalizedStatus === 'PLANNED') {
        d.progress = 0;
        d.startAt = '';
        d.endAt = '';
        d.actualHours = '';
      } else {
        if (!d.startDate) d.startDate = today;
        if (startActive && !d.startAt) d.startAt = now;
        if (!d.endDate) d.endDate = d.startDate;
        d.endAt = '';
        d.actualHours = '';
        if (startActive && (!Number(d.progress) || Number(d.progress) < 15)) {
          d.progress = 15;
        }
      }
      const stObj = getStatusObj(normalizedStatus);
      const label = appState.lang === 'fr' ? stObj.fr : stObj.en;
      const startStateLabel = startActive ? 'Start Active' : 'Start Inactive';
      task.history = [
        {
          id: 'H-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
          timestamp: now,
          actor: activeUser.username,
          section: task.section,
          summary: `${label} (${startStateLabel}) — ${task.subJobs[jobIndex]}`,
          detail: `${d.startDate || ''} → ${d.endDate || ''} • ${label}`
        },
        ...(task.history || [])
      ];
      task.updatedAt = now;
      Object.assign(task, summarizeJobs(task.jobDetails));
      await commitState({ sync: true });
      showToast(
        appState.lang === 'fr' ? `Statut "${label}" mis à jour.` : `Status updated to "${label}".`,
        'success'
      );
    }

    const EDITORS = {
      teams: { title: 'Équipes SH-ARRET', fields: [['name', 'Nom équipe'], ['section', 'Section'], ['shift', 'Poste']] },
      mechanics: { title: 'Mécaniciens & Spécialistes', fields: [['name', 'Nom mécanicien'], ['section', 'Section'], ['specialty', 'Spécialité']] },
      sections: { title: 'Sections de Maintenance (Titres)', fields: [['name', 'Nom section']] },
      equipment: { title: 'Équipements Laminoir SH-ARRET', fields: [['name', 'Nom équipement'], ['zone', 'Zone'], ['section', 'Section']] }
    };

    function editorCard(kind) {
      const cfg = EDITORS[kind];
      const admin = isAdminRole();
      const cls = 'flex-1 min-w-[110px] rounded border border-slate-300 bg-white px-2 py-1 text-xs';
      const row = (item) => `
        <div class="flex flex-wrap items-center gap-1.5 py-1.5" data-row="${kind}" data-id="${esc(item.id || '')}">
          ${cfg.fields.map(([f, label]) => f === 'section'
            ? `<select data-f="${f}" class="${cls}" ${admin ? '' : 'disabled'}>${appState.sections.map((x) => `<option value="${esc(x.id)}" ${item.section === x.id ? 'selected' : ''}>${esc(x.name)}</option>`).join('')}</select>`
            : `<input data-f="${f}" value="${esc(item[f] || '')}" placeholder="${label}" class="${cls}" ${admin ? '' : 'disabled'} />`).join('')}
          ${admin ? `<button type="button" data-save class="px-2.5 py-1 rounded bg-sky-600 text-white text-xs font-bold">${item.id ? 'Enregistrer' : 'Ajouter'}</button>` : ''}
          ${admin && item.id ? '<button type="button" data-remove class="px-2.5 py-1 rounded bg-rose-100 text-rose-900 text-xs font-bold">Supprimer</button>' : ''}
        </div>`;
      return `
        <div class="bg-white rounded-xl border border-slate-200 p-4 space-y-2">
          <h2 class="text-sm font-extrabold text-slate-900">${cfg.title}</h2>
          <div class="divide-y divide-slate-100">${appState[kind].map(row).join('')}</div>
          ${admin ? `<div class="border-t border-slate-300">${row({})}</div>` : ''}
        </div>`;
    }

    async function saveEditorRow(row) {
      if (!isAdminRole()) return;
      const kind = row.dataset.row;
      const values = Object.fromEntries([...row.querySelectorAll('[data-f]')].map((el) => [el.dataset.f, el.value.trim()]));
      const item = appState[kind].find((x) => x.id === row.dataset.id);
      if (!values.name) return showToast('Le nom est obligatoire.', 'error');
      if (kind === 'teams' && appState.teams.some((t) => t !== item && t.name === values.name)) return showToast('Ce nom existe déjà.', 'error');
      if (item) {
        const field = { teams: 'team', equipment: 'equipment' }[kind];
        if (field) appState.tasks.forEach((t) => { if (t[field] === item.name) t[field] = values.name; });
        if (kind === 'teams') appState.mechanics.forEach((m) => { if (m.team === item.name) m.team = values.name; });
        Object.assign(item, values);
      } else {
        const extra = kind === 'sections' ? { code: values.name.slice(0, 3).toUpperCase(), color: 'bg-slate-100 text-slate-900 border-slate-300' } : {};
        appState[kind] = [...appState[kind], { id: kind.slice(0, 3).toUpperCase() + '-' + Date.now(), ...extra, ...values }];
      }
      await commitState({ sync: true });
      showToast('Enregistré.');
    }

    function removeEditorRow(row) {
      if (!isAdminRole()) return;
      const kind = row.dataset.row;
      const item = appState[kind].find((x) => x.id === row.dataset.id);
      if (!item) return;
      const used = kind === 'sections' && [appState.tasks, appState.users, appState.teams, appState.mechanics, appState.equipment]
        .some((list) => list.some((x) => x.section === item.id));
      if (used || (kind === 'sections' && appState.sections.length === 1)) return showToast('Section utilisée : suppression impossible.', 'error');
      confirmActionModal({
        title: msg('confirmDelete'),
        prompt: item.name,
        onConfirm: async () => {
          appState[kind] = appState[kind].filter((x) => x.id !== item.id);
          if (kind === 'teams') appState.tasks.forEach((t) => { if (t.team === item.name) t.team = ''; });
          await commitState({ sync: true });
        }
      });
    }

    function editHistoryRowByAdmin(taskId, jobIndex, jobText, startDate, endDate, statusVal) {
      if (!isAdminRole()) {
        showToast(
          appState.lang === 'fr'
            ? 'Seul le Bureau des Méthodes peut modifier l’historique.'
            : 'Only Bureau des Méthodes can edit maintenance history.',
          'error'
        );
        return;
      }
      const task = appState.tasks.find((t) => t.id === taskId);
      if (!task) return;
      const idx = Number(jobIndex);
      const fr = appState.lang === 'fr';

      showModal(`
        <div class="px-5 py-3.5 bg-slate-900 text-white flex items-center justify-between">
          <h3 class="text-sm sm:text-base font-extrabold">${esc(fr ? 'Modifier Historique Maintenance' : 'Edit Maintenance History')}</h3>
          <button type="button" id="hist-edit-x" class="text-slate-300 hover:text-white font-bold px-2 py-0.5 rounded">✕</button>
        </div>
        <form id="hist-edit-form" class="p-5 space-y-3">
          <label class="block text-xs font-bold text-slate-700">${esc(fr ? 'Travaux' : 'Job')}
            <input id="he-job" type="text" value="${esc(jobText || '')}" class="w-full mt-1 rounded-lg border border-slate-300 px-3 py-2 text-xs" />
          </label>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <label class="block text-xs font-bold text-slate-700">${esc(fr ? 'Date début' : 'Start date')}
              <input id="he-start" type="date" value="${esc(startDate || '')}" class="w-full mt-1 rounded-lg border border-slate-300 px-3 py-2 text-xs" />
            </label>
            <label class="block text-xs font-bold text-slate-700">${esc(fr ? 'Date fin' : 'End date')}
              <input id="he-end" type="date" value="${esc(endDate || '')}" class="w-full mt-1 rounded-lg border border-slate-300 px-3 py-2 text-xs" />
            </label>
            <label class="block text-xs font-bold text-slate-700">${esc(fr ? 'Statut' : 'Status')}
              <select id="he-status" class="w-full mt-1 rounded-lg border border-slate-300 px-3 py-2 text-xs bg-white">
                ${WORK_STATUSES.map((st) => `<option value="${esc(st.id)}" ${st.id === statusVal ? 'selected' : ''}>${esc(fr ? st.fr : st.en)}</option>`).join('')}
              </select>
            </label>
          </div>
          <div class="pt-3 border-t border-slate-200 flex items-center justify-end gap-2">
            <button type="button" id="he-cancel" class="px-4 py-2 rounded-lg border border-slate-300 text-slate-700 hover:bg-slate-50 text-xs font-semibold">${esc(msg('cancel'))}</button>
            <button type="submit" class="px-4 py-2 rounded-lg bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold">${esc(fr ? 'Enregistrer' : 'Save')}</button>
          </div>
        </form>
      `);

      document.getElementById('hist-edit-x').onclick = hideModal;
      document.getElementById('he-cancel').onclick = hideModal;
      document.getElementById('hist-edit-form').onsubmit = async (e) => {
        e.preventDefault();
        const nextJob = (document.getElementById('he-job').value || '').trim();
        const nextStart = document.getElementById('he-start').value || '';
        const nextEnd = document.getElementById('he-end').value || '';
        const nextStatus = document.getElementById('he-status').value || 'PLANNED';
        if (!nextJob) {
          showToast(fr ? 'Le libellé du travail est requis.' : 'Job description is required.', 'error');
          return;
        }
        if (Array.isArray(task.subJobs) && idx >= 0 && idx < task.subJobs.length) {
          task.subJobs[idx] = nextJob;
        }
        if (Array.isArray(task.jobDetails) && idx >= 0 && idx < task.jobDetails.length) {
          task.jobDetails[idx] = {
            ...task.jobDetails[idx],
            startDate: nextStart,
            endDate: nextEnd,
            status: nextStatus,
            progress: nextStatus === 'COMPLETED' ? 100 : (nextStatus === 'PLANNED' ? 0 : (Number(task.jobDetails[idx].progress) || 25))
          };
          Object.assign(task, summarizeJobs(task.jobDetails));
        }
        task.updatedAt = new Date().toISOString();
        hideModal();
        await commitState({ sync: true });
        showToast(fr ? 'Historique mis à jour.' : 'History updated.', 'success');
      };
    }

    function deleteHistoryRowByAdmin(taskId, jobIndex, jobText) {
      if (!isAdminRole()) {
        showToast(
          appState.lang === 'fr'
            ? 'Seul le Bureau des Méthodes peut supprimer l’historique.'
            : 'Only Bureau des Méthodes can delete maintenance history.',
          'error'
        );
        return;
      }
      const task = appState.tasks.find((t) => t.id === taskId);
      if (!task) return;
      const idx = Number(jobIndex);
      const fr = appState.lang === 'fr';
      confirmActionModal({
        title: msg('deleteHistoryRecord'),
        prompt: fr
          ? 'Supprimer définitivement cette ligne d’historique de maintenance ?'
          : 'Permanently delete this maintenance history row?',
        extra: jobText || '',
        onConfirm: async () => {
          if (Array.isArray(task.subJobs) && task.subJobs.length > 1 && idx >= 0 && idx < task.subJobs.length) {
            task.subJobs.splice(idx, 1);
            if (Array.isArray(task.jobDetails) && idx < task.jobDetails.length) {
              task.jobDetails.splice(idx, 1);
              Object.assign(task, summarizeJobs(task.jobDetails));
            }
            task.updatedAt = new Date().toISOString();
          } else {
            appState.tasks = appState.tasks.filter((t) => t.id !== taskId);
          }
          await commitState({ sync: true });
          showToast(fr ? 'Ligne d’historique supprimée.' : 'History row deleted.', 'success');
        }
      });
    }

    function deleteBulkHistoryRows() {
      if (!isAdminRole()) {
        showToast(
          appState.lang === 'fr'
            ? 'Seul le Bureau des Méthodes peut supprimer l’historique.'
            : 'Only Bureau des Méthodes can delete maintenance history.',
          'error'
        );
        return;
      }
      const items = [...selectedHistKeys]
        .map((key) => {
          const [taskId, idxStr] = key.split('::');
          const task = appState.tasks.find((t) => t.id === taskId);
          const idx = Number(idxStr);
          if (!task || Number.isNaN(idx) || idx < 0 || idx >= task.subJobs.length) return null;
          return { key, task, idx, label: task.subJobs[idx] };
        })
        .filter(Boolean);
      if (items.length === 0) return;

      const fr = appState.lang === 'fr';
      confirmActionModal({
        title: fr ? `Supprimer l’historique sélectionné (${items.length})` : `Delete Selected History (${items.length})`,
        prompt: fr
          ? `Supprimer définitivement ${items.length} ligne(s) sélectionnée(s) de l’historique ?`
          : `Permanently delete ${items.length} selected row(s) from maintenance history?`,
        extra: items.map((x) => x.label).slice(0, 6).join(' • '),
        onConfirm: async () => {
          const byTask = new Map();
          items.forEach(({ task, idx }) => {
            if (!byTask.has(task.id)) byTask.set(task.id, new Set());
            byTask.get(task.id).add(idx);
          });
          const tasksToRemove = new Set();
          byTask.forEach((idxSet, taskId) => {
            const task = appState.tasks.find((t) => t.id === taskId);
            if (!task) return;
            const remainingJobs = [];
            const remainingDetails = [];
            task.subJobs.forEach((sj, i) => {
              if (!idxSet.has(i)) {
                remainingJobs.push(sj);
                if (Array.isArray(task.jobDetails) && task.jobDetails[i]) {
                  remainingDetails.push(task.jobDetails[i]);
                }
              }
            });
            if (remainingJobs.length === 0) {
              tasksToRemove.add(taskId);
            } else {
              task.subJobs = remainingJobs;
              task.jobDetails = remainingDetails;
              if (task.jobDetails.length > 0) {
                Object.assign(task, summarizeJobs(task.jobDetails));
              }
              task.updatedAt = new Date().toISOString();
            }
          });
          if (tasksToRemove.size > 0) {
            appState.tasks = appState.tasks.filter((t) => !tasksToRemove.has(t.id));
          }
          selectedHistKeys.clear();
          await commitState({ sync: true });
          showToast(
            fr ? `${items.length} ligne(s) d’historique supprimée(s).` : `${items.length} history row(s) deleted.`,
            'success'
          );
        }
      });
    }

    function renderHistoryView() {
      const fr = appState.lang === 'fr';
      const canEditHist = isAdminRole();
      const rows = getFilteredWorkOrders().flatMap((task) =>
        task.subJobs
          .map((job, i) => ({ task, job, i, d: task.jobDetails[i] || {} }))
          .filter(({ d }) => filterState.status === 'ALL' || d.status === filterState.status));
      rows.sort((a, b) => String(b.d.startDate || '').localeCompare(String(a.d.startDate || '')));

      const visibleHistKeys = rows.map(({ task, i }) => `${task.id}::${i}`);
      const selectedHistCount = visibleHistKeys.filter((k) => selectedHistKeys.has(k)).length;
      const allHistSelected = visibleHistKeys.length > 0 && selectedHistCount === visibleHistKeys.length;

      const heads = fr
        ? ['Zone', 'Travaux', 'Équipe', 'Date début', 'Date fin', 'Statut', ...(canEditHist ? ['Actions'] : [])]
        : ['Zone', 'Job', 'Team', 'Start date', 'End date', 'Status', ...(canEditHist ? ['Actions'] : [])];
      const colSpan = heads.length + (canEditHist ? 1 : 0);
      return `
        <div class="space-y-3">
          ${renderFilterControls()}
          <div class="bg-white rounded-lg border border-slate-200 p-3.5 flex flex-wrap items-center justify-between gap-2">
            <h2 class="text-sm font-extrabold text-slate-900">${esc(msg('navHistory'))}</h2>
            ${
              canEditHist && selectedHistCount > 0
                ? `<button type="button" id="btn-bulk-del-hist" class="px-3 py-1.5 rounded-lg bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold">
                    ${fr ? `Supprimer sélection (${selectedHistCount})` : `Delete Selected (${selectedHistCount})`}
                  </button>`
                : ''
            }
          </div>
          <div class="bg-white rounded-lg border border-slate-200 overflow-x-auto">
            <table class="w-full text-xs border-collapse">
              <thead class="bg-slate-900 text-white"><tr>
                ${canEditHist ? `<th class="p-2 w-8 text-center"><input type="checkbox" id="hist-select-all" aria-label="${fr ? 'Tout sélectionner' : 'Select all'}" ${allHistSelected ? 'checked' : ''} /></th>` : ''}
                ${heads.map((x) => `<th class="p-2 text-left whitespace-nowrap">${x}</th>`).join('')}
              </tr></thead>
              <tbody>${
                rows.length
                  ? rows.map(({ task, job, i, d }) => {
                      const st = getStatusObj(d.status);
                      const rowKey = `${task.id}::${i}`;
                      const isChecked = selectedHistKeys.has(rowKey);
                      return `<tr class="border-t border-slate-200 hover:bg-slate-50">
                          ${canEditHist ? `<td class="p-2 text-center"><input type="checkbox" data-hist-sel="${esc(rowKey)}" aria-label="${esc(job)}" ${isChecked ? 'checked' : ''} /></td>` : ''}
                          <td data-user class="p-2">${esc(task.zone || '—')}</td>
                          <td data-user class="p-2 min-w-[220px]">${esc(job)}</td>
                          <td data-user class="p-2 whitespace-nowrap">${esc(task.team || '—')}</td>
                          <td class="p-2 whitespace-nowrap">${esc(formatDdMmYyyy(d.startDate) || '—')}</td>
                          <td class="p-2 whitespace-nowrap">${esc(formatDdMmYyyy(d.endDate) || '—')}</td>
                          <td class="p-2 whitespace-nowrap"><span class="px-2 py-0.5 rounded border font-bold ${st.badge}">${esc(fr ? st.fr : st.en)}</span></td>
                          ${
                            canEditHist
                              ? `<td class="p-2 whitespace-nowrap">
                                  <div class="flex items-center gap-1">
                                    <button type="button" data-hist-edit-task="${esc(task.id)}" data-hist-edit-idx="${i}" data-hist-job="${esc(job)}" data-hist-start="${esc(d.startDate || '')}" data-hist-end="${esc(d.endDate || '')}" data-hist-status="${esc(d.status || 'PLANNED')}" class="px-2 py-0.5 rounded bg-sky-100 text-sky-900 text-xs font-bold" title="${esc(fr ? 'Modifier' : 'Edit')}">✎</button>
                                    <button type="button" data-hist-del-task="${esc(task.id)}" data-hist-del-idx="${i}" data-hist-job="${esc(job)}" class="px-2 py-0.5 rounded bg-rose-100 text-rose-900 text-xs font-bold" title="${esc(fr ? 'Supprimer' : 'Delete')}">✕</button>
                                  </div>
                                </td>`
                              : ''
                          }
                        </tr>`;
                    }).join('')
                  : `<tr><td colspan="${colSpan}" class="p-6 text-center text-slate-500">${fr ? 'Aucun historique.' : 'No history.'}</td></tr>`
              }</tbody>
            </table>
          </div>
        </div>`;
    }

    function renderReportsView() {
      const lang = appState.lang === 'en' ? 'en' : 'fr';
      const list = getFilteredWorkOrders();
      const activeRep = REPORT_CATALOG.find((r) => r.id === selectedReportId) || REPORT_CATALOG[0];
      const activeRepLoc = activeRep[lang] || activeRep.fr;

      let filteredByReport = list;
      if (activeRep.id === 3) filteredByReport = list.filter((x) => x.status === 'IN_PROGRESS');
      else if (activeRep.id === 4) filteredByReport = list.filter((x) => x.status === 'WAITING_PARTS');
      else if (activeRep.id === 5) filteredByReport = list.filter((x) => x.status === 'ON_HOLD');
      else if (activeRep.id === 6) filteredByReport = list.filter((x) => x.status === 'COMPLETED');
      else if (activeRep.id === 7) filteredByReport = list.filter((x) => x.status === 'COMPLETED');

      return `
        <div class="space-y-3">
          <div class="bg-white rounded-lg border border-slate-200 p-3.5 space-y-2.5 no-print">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h2 class="text-xs sm:text-sm font-extrabold text-slate-900">${lang === 'en' ? '12 SH-ARRET Reports' : '12 Rapports SH-ARRET'}</h2>
              <button type="button" id="rep-print-btn" class="px-3.5 py-1.5 rounded-lg bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold">
                ${lang === 'en' ? 'Print / PDF' : 'Imprimer / PDF'}
              </button>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2">
              ${REPORT_CATALOG.map(
                (r) => {
                  const rLoc = r[lang] || r.fr;
                  return `
                <button type="button" data-select-rep="${r.id}" class="text-left p-2 rounded-lg border text-xs transition ${
                  r.id === activeRep.id
                    ? 'bg-sky-50 border-sky-400 text-sky-950 font-bold'
                    : 'bg-white border-slate-200 hover:bg-slate-50 text-slate-800'
                }">
                  <div class="font-bold">${esc(rLoc.title)}</div>
                  <div class="text-[11px] text-slate-500 mt-0.5">${esc(rLoc.desc)}</div>
                </button>
              `;
                }
              ).join('')}
            </div>
          </div>

          <div class="bg-white rounded-lg border border-slate-200 p-3.5 space-y-2.5">
            <div class="flex items-center justify-between border-b border-slate-200 pb-2">
              <div>
                <h3 class="text-sm font-extrabold text-slate-900">${esc(activeRepLoc.title)}</h3>
                <p class="text-xs text-slate-500">${esc(activeRepLoc.desc)}</p>
              </div>
              <span class="text-xs font-bold text-slate-700">${filteredByReport.length} ${lang === 'en' ? 'item(s)' : 'élément(s)'}</span>
            </div>

            <div class="space-y-2">
              ${filteredByReport
                .map((item) => {
                  const sec = getSectionObj(item.section);
                  const st = getStatusObj(item.status);
                  return `
                    <div class="p-2.5 rounded-lg border border-slate-200 text-xs flex flex-wrap items-start justify-between gap-2">
                      <div>
                        <div class="font-extrabold text-slate-900">${esc(sec.name)} — ${esc(item.code)} (${esc(item.equipment)})</div>
                        <ul data-user class="job-subtitle-list text-slate-700 mt-1">
                          ${item.subJobs.map((sj) => `<li>${esc(sj)}</li>`).join('')}
                        </ul>
                      </div>
                      <div class="text-right">
                        <span class="px-2 py-0.5 rounded border text-[10px] font-bold ${st.badge}">${esc(appState.lang === 'fr' ? st.fr : st.en)}</span>
                        <div class="text-xs font-bold text-slate-800 mt-1">${item.progress}%${item.estHours !== '' ? ` • ${item.estHours}h` : ''}</div>
                      </div>
                    </div>
                  `;
                })
                .join('')}
            </div>
          </div>
        </div>
      `;
    }

    // Settings, JSON Backup/Restore, Remote Sync & Director / Admin Account Management
    function renderSettingsView() {
      const cfg = appState.syncSettings || {};
      const adminFlag = isAdminRole();

      return `
        <div class="space-y-3.5">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-3.5">
            <div class="bg-white rounded-lg border border-slate-200 p-4 space-y-2.5">
              <h2 class="text-sm font-extrabold text-slate-900">Sauvegarde & Restauration JSON</h2>
              <p class="text-xs text-slate-600">
                Stockage local IndexedDB avec diffusion inter-onglets BroadcastChannel.
              </p>
              <div class="flex flex-wrap gap-2">
                <button type="button" id="cfg-export-json" class="px-3.5 py-2 rounded-lg bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold">
                  Exporter JSON
                </button>
                <label class="px-3.5 py-2 rounded-lg border border-slate-300 hover:bg-slate-50 text-slate-800 text-xs font-bold cursor-pointer">
                  Importer JSON
                  <input id="cfg-import-file" type="file" accept=".json,application/json" class="hidden" />
                </label>
              </div>
            </div>

            <div class="bg-white rounded-lg border border-slate-200 p-4 space-y-2.5">
              <h2 class="text-sm font-extrabold text-slate-900">Synchronisation Distante JSON</h2>
              <input id="cfg-sync-url" type="url" value="${esc(cfg.endpointUrl || '')}" placeholder="https://example.com/sh-arret-endpoint" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-xs sm:text-sm outline-none focus:ring-2 focus:ring-sky-500" />
              <label class="flex items-center gap-2 text-xs font-semibold text-slate-700 cursor-pointer">
                <input id="cfg-sync-auto" type="checkbox" ${cfg.autoSync ? 'checked' : ''} class="rounded border-slate-300 text-sky-600" />
                <span>Synchronisation automatique</span>
              </label>
              <div class="text-xs text-slate-500">
                ${esc(cfg.lastSyncMessage || '')} ${cfg.lastSyncAt ? `(${esc(cfg.lastSyncAt)})` : ''}
              </div>
              <button type="button" id="cfg-save-sync" class="px-3.5 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">
                Enregistrer Sync
              </button>
            </div>
          </div>

          ${adminFlag ? `<div class="bg-white rounded-lg border border-slate-200 p-4 space-y-2.5">
            <h2 class="text-sm font-extrabold text-slate-900">${appState.lang === 'en' ? 'Manager Permission' : 'Permission du Manager'}</h2>
            <label class="flex items-center gap-2 text-xs font-semibold text-slate-700 cursor-pointer">
              <input id="cfg-manager-edit" type="checkbox" ${appState.managerCanEdit ? 'checked' : ''} class="rounded border-slate-300 text-sky-600" />
              <span>${appState.lang === 'en' ? 'Allow the Manager to edit work orders and use + New Work Order' : 'Autoriser le Manager à modifier les interventions et à utiliser + Nouvelle Intervention'}</span>
            </label>
          </div>` : ''}

          <div class="bg-white rounded-lg border border-slate-200 p-4 space-y-2.5">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <h2 class="text-sm font-extrabold text-slate-900">Comptes & Mots de Passe — Director & Équipes (Bureau des Méthodes uniquement)</h2>
                <p class="text-xs text-slate-600">${esc(msg('adminPasswordPolicy'))}</p>
              </div>
              <span class="px-2.5 py-0.5 rounded-full text-xs font-bold ${adminFlag ? 'bg-amber-100 text-amber-900 border border-amber-300' : 'bg-slate-100 text-slate-600 border border-slate-200'}">
                ${adminFlag ? 'ADMIN ACTIF' : 'LECTURE SEULE'}
              </span>
            </div>

            <div class="divide-y divide-slate-100">
              ${appState.users
                .map(
                  (u) => `
                  <div class="py-2 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                    <div class="text-xs sm:text-sm">
                      <span class="font-bold text-slate-900">${esc(displayUserLabel(u))}</span>
                      <span class="text-slate-500 ml-2">(${esc(u.username)} • ${esc(u.role === 'SUPERVISOR' ? 'DIRECTOR' : u.role)} • ${esc(u.section)})</span>
                    </div>
                    ${
                      adminFlag
                        ? `<div class="flex items-center gap-2">
                            <input id="admin-pwd-${esc(u.id)}" type="text" value="${esc(u.password)}" class="rounded-lg border border-slate-300 px-2.5 py-1 text-xs w-36 sm:w-44" />
                            <button type="button" data-set-pwd="${esc(u.id)}" class="px-3 py-1 rounded-lg bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold">Mettre à jour</button>
                          </div>`
                        : `<span class="text-xs text-slate-400">Réservé Admin</span>`
                    }
                  </div>
                `
                )
                .join('')}
            </div>
          </div>
        </div>
      `;
    }

    function renderApp() {
      if (appState.lang !== 'fr' && appState.lang !== 'en') appState.lang = 'en';
      if (!activeUser) {
        renderLoginView();
        return;
      }

      if (!isAdminRole() && ['history', 'reports', 'settings'].includes(currentView)) currentView = 'planning';
      if (!isSupervisorOrAdmin() && currentView === 'dashboard') currentView = 'planning';
      let bodyHtml = '';
      if (currentView === 'planning') bodyHtml = renderPlanningView();
      else if (currentView === 'history') bodyHtml = renderHistoryView();
      else if (currentView === 'reports') bodyHtml = renderReportsView();
      else if (currentView === 'settings') bodyHtml = renderSettingsView();
      else bodyHtml = renderDashboardView();

      document.documentElement.lang = appState.lang;
      document.title = appState.lang === 'en'
        ? 'LAMINOIR SH-ARRET — Rolling Mill Maintenance Management System'
        : 'LAMINOIR SH-ARRET — Système de Gestion de Maintenance d’Arrêt Laminoir';

      document.getElementById('app-root').innerHTML = `
        ${renderHeaderAndNav()}
        <main class="flex-1 w-full max-w-full mx-auto p-2 sm:p-3">
          ${bodyHtml}
        </main>
      `;

      translateTree(document.body);
      wireEventHandlers();
    }

    function resetAllFilters() {
      const lockedSection =
        activeUser && activeUser.role === 'TEAM' && activeUser.section && activeUser.section !== 'ALL'
          ? activeUser.section
          : 'ALL';
      filterState = { search: '', section: lockedSection, status: 'ALL', dateStart: '', dateEnd: '' };
      renderApp();
    }

    function wireEventHandlers() {
      document.getElementById('top-new-wo')?.addEventListener('click', () => {
        if (!canManageWork()) {
          showToast(
            appState.lang === 'fr'
              ? 'Accès réservé au Bureau des Méthodes.'
              : 'Bureau des Méthodes access required.',
            'error'
          );
          return;
        }
        openWorkOrderModal(null);
      });
      document.getElementById('top-lang-btn')?.addEventListener('click', async () => {
        appState.lang = appState.lang === 'fr' ? 'en' : 'fr';
        await commitState();
      });
      document.getElementById('top-logout-btn')?.addEventListener('click', doLogout);

      document.querySelectorAll('.nav-tab-item').forEach((btn) => {
        btn.addEventListener('click', () => {
          currentView = btn.getAttribute('data-nav-tab');
          renderApp();
        });
      });

      const sInp = document.getElementById('f-search');
      if (sInp) {
        sInp.oninput = (e) => {
          filterState.search = e.target.value;
          const caret = e.target.selectionStart;
          renderApp();
          const re = document.getElementById('f-search');
          if (re) {
            re.focus();
            re.setSelectionRange(caret, caret);
          }
        };
      }
      document.getElementById('f-search-clear')?.addEventListener('click', () => {
        filterState.search = '';
        renderApp();
        document.getElementById('f-search')?.focus();
      });
      document.getElementById('f-section')?.addEventListener('change', (e) => {
        filterState.section = e.target.value;
        renderApp();
      });
      document.getElementById('f-status')?.addEventListener('change', (e) => {
        filterState.status = e.target.value;
        renderApp();
      });
      document.getElementById('f-start')?.addEventListener('change', (e) => {
        filterState.dateStart = e.target.value;
        renderApp();
      });
      document.getElementById('f-end')?.addEventListener('change', (e) => {
        filterState.dateEnd = e.target.value;
        renderApp();
      });
      document.getElementById('f-clear')?.addEventListener('click', resetAllFilters);
      document.getElementById('f-clear-inline')?.addEventListener('click', resetAllFilters);

      document.querySelectorAll('[data-add-sec]').forEach((btn) => {
        btn.addEventListener('click', () => {
          if (!canManageWork()) return;
          openWorkOrderModal(null, btn.getAttribute('data-add-sec'));
        });
      });
      document.querySelectorAll('[data-go-plan-sec]').forEach((btn) => {
        btn.addEventListener('click', () => {
          filterState.section = btn.getAttribute('data-go-plan-sec');
          currentView = 'planning';
          renderApp();
        });
      });

      document.querySelectorAll('[data-edit-wo]').forEach((btn) => {
        btn.addEventListener('click', () => {
          const tObj = appState.tasks.find((x) => x.id === btn.getAttribute('data-edit-wo'));
          if (tObj) openWorkOrderModal(tObj);
        });
      });

      document.querySelectorAll('[data-team-wo]').forEach((sel) => {
        sel.addEventListener('change', async () => {
          const task = appState.tasks.find((x) => x.id === sel.getAttribute('data-team-wo'));
          if (!task || !canEditTask(task)) return;
          const nowIso = new Date().toISOString();
          task.team = sel.value;
          task.updatedAt = nowIso;
          task.history = [{
            id: 'H-' + Date.now(), timestamp: nowIso, actor: activeUser.username, section: task.section,
            summary: `${task.code} — Équipe : ${sel.value || '—'}`, detail: ''
          }, ...(task.history || [])];
          await commitState({ sync: true });
        });
      });

      document.querySelectorAll('[data-del-job]').forEach((btn) => {
        btn.addEventListener('click', () => {
          const task = appState.tasks.find((x) => x.id === btn.getAttribute('data-job-task'));
          if (!task || !canEditTask(task)) return;
          if (task.subJobs.length === 1) return deleteWorkOrderWithConfirm(task.id);
          const i = Number(btn.getAttribute('data-del-job'));
          confirmActionModal({
            title: msg('confirmDelete'),
            prompt: task.subJobs[i],
            onConfirm: async () => {
              const task = appState.tasks.find((x) => x.id === btn.getAttribute('data-job-task'));
              if (!task || task.subJobs.length <= 1) return;
              task.subJobs.splice(i, 1);
              task.jobDetails.splice(i, 1);
              task.updatedAt = new Date().toISOString();
              await commitState({ sync: true });
            }
          });
        });
      });

      document.querySelectorAll('[data-job-action]').forEach((btn) =>
        btn.addEventListener('click', async () => {
          await runJobStartFinish(btn.getAttribute('data-job-task'), Number(btn.getAttribute('data-job-index')), btn.getAttribute('data-job-action'));
        })
      );

      document.querySelectorAll('[data-hold-parts-task]').forEach((sel) =>
        sel.addEventListener('change', async () => {
          await applyHoldOrWaitingPartsStatus(
            sel.getAttribute('data-hold-parts-task'),
            Number(sel.getAttribute('data-hold-parts-index')),
            sel.value,
            sel.getAttribute('data-start-active') === '1'
          );
        })
      );

      document.querySelectorAll('[data-row]').forEach((row) => {
        row.querySelector('[data-save]')?.addEventListener('click', () => saveEditorRow(row));
        row.querySelector('[data-remove]')?.addEventListener('click', () => removeEditorRow(row));
      });

      document.getElementById('plan-select-all')?.addEventListener('change', (e) => {
        const checked = e.target.checked;
        document.querySelectorAll('[data-plan-sel]').forEach((cb) => {
          const k = cb.getAttribute('data-plan-sel');
          if (checked) selectedPlanKeys.add(k);
          else selectedPlanKeys.delete(k);
        });
        renderApp();
      });
      document.querySelectorAll('[data-plan-sel]').forEach((cb) => {
        cb.addEventListener('change', (e) => {
          const k = cb.getAttribute('data-plan-sel');
          if (e.target.checked) selectedPlanKeys.add(k);
          else selectedPlanKeys.delete(k);
          renderApp();
        });
      });
      document.getElementById('btn-bulk-del-plan')?.addEventListener('click', () => {
        deleteBulkPlanningRows();
      });

      document.getElementById('hist-select-all')?.addEventListener('change', (e) => {
        const checked = e.target.checked;
        document.querySelectorAll('[data-hist-sel]').forEach((cb) => {
          const k = cb.getAttribute('data-hist-sel');
          if (checked) selectedHistKeys.add(k);
          else selectedHistKeys.delete(k);
        });
        renderApp();
      });
      document.querySelectorAll('[data-hist-sel]').forEach((cb) => {
        cb.addEventListener('change', (e) => {
          const k = cb.getAttribute('data-hist-sel');
          if (e.target.checked) selectedHistKeys.add(k);
          else selectedHistKeys.delete(k);
          renderApp();
        });
      });
      document.getElementById('btn-bulk-del-hist')?.addEventListener('click', () => {
        deleteBulkHistoryRows();
      });

      document.querySelectorAll('[data-hist-edit-task]').forEach((btn) => {
        btn.addEventListener('click', () => {
          editHistoryRowByAdmin(
            btn.getAttribute('data-hist-edit-task'),
            btn.getAttribute('data-hist-edit-idx'),
            btn.getAttribute('data-hist-job'),
            btn.getAttribute('data-hist-start'),
            btn.getAttribute('data-hist-end'),
            btn.getAttribute('data-hist-status')
          );
        });
      });
      document.querySelectorAll('[data-hist-del-task]').forEach((btn) => {
        btn.addEventListener('click', () => {
          deleteHistoryRowByAdmin(
            btn.getAttribute('data-hist-del-task'),
            btn.getAttribute('data-hist-del-idx'),
            btn.getAttribute('data-hist-job')
          );
        });
      });
      document.querySelectorAll('[data-del-h-id]').forEach((btn) => {
        btn.addEventListener('click', () => {
          deleteHistoryEventByAdmin(btn.getAttribute('data-del-h-task'), btn.getAttribute('data-del-h-id'));
        });
      });
      document.getElementById('btn-del-all-hist')?.addEventListener('click', () => {
        deleteAllHistoryByAdmin();
      });

      document.querySelectorAll('[data-select-rep]').forEach((btn) => {
        btn.addEventListener('click', () => {
          selectedReportId = Number(btn.getAttribute('data-select-rep'));
          renderApp();
        });
      });
      document.getElementById('rep-print-btn')?.addEventListener('click', () => window.print());

      document.getElementById('cfg-export-json')?.addEventListener('click', () => {
        const blob = new Blob([JSON.stringify(appState, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `laminoir-sh-arret-${new Date().toISOString().slice(0, 10)}.json`;
        document.body.appendChild(a);
        a.click();
        a.remove();
        URL.revokeObjectURL(url);
        showToast(appState.lang === 'en' ? 'JSON backup exported.' : 'Sauvegarde JSON exportée.', 'success');
      });

      document.getElementById('cfg-import-file')?.addEventListener('change', async (e) => {
        const f = e.target.files?.[0];
        if (!f) return;
        try {
          const parsed = JSON.parse(await f.text());
          if (!parsed || !Array.isArray(parsed.tasks)) throw new Error('Not a SH-ARRET backup');
          appState = normalizeAppState(parsed);
          await commitState({ sync: true });
          showToast(appState.lang === 'en' ? 'JSON imported successfully.' : 'JSON importé avec succès.', 'success');
        } catch (_) {
          e.target.value = '';
          showToast(appState.lang === 'en' ? 'Invalid JSON file.' : 'Fichier JSON invalide.', 'error');
        }
      });

      document.getElementById('cfg-save-sync')?.addEventListener('click', async () => {
        appState.syncSettings.endpointUrl = (document.getElementById('cfg-sync-url')?.value || '').trim();
        appState.syncSettings.autoSync = Boolean(document.getElementById('cfg-sync-auto')?.checked);
        await commitState({ sync: true });
        showToast(appState.lang === 'en' ? 'Sync settings saved.' : 'Paramètres de sync enregistrés.', 'success');
      });

      document.getElementById('cfg-manager-edit')?.addEventListener('change', async (e) => {
        if (!isAdminRole()) return;
        appState.managerCanEdit = e.target.checked;
        await commitState({ sync: true });
        showToast(appState.lang === 'en' ? 'Permission saved.' : 'Permission enregistrée.', 'success');
      });

      document.querySelectorAll('[data-set-pwd]').forEach((btn) => {
        btn.addEventListener('click', async () => {
          const uid = btn.getAttribute('data-set-pwd');
          const inp = document.getElementById(`admin-pwd-${uid}`);
          if (inp) await setAccountPasswordByAdmin(uid, inp.value);
        });
      });
    }

    // -------------------------------------------------------------------------
    // TRANSLATION HELPERS
    // -------------------------------------------------------------------------
    const JOB_TRANSLATIONS = new Map([
      ['Dépose chapeaux et contrôle paliers d’appui cage dégrossisseuse', 'Remove bearing chocks and inspect roughing stand backup bearings'],
      ['Vérification alignement allonges et calage axial', 'Verify spindle alignment and axial shimming'],
      ['Remontage et serrage au couple dynamométrique', 'Reassemble and torque with calibrated torque wrench'],
      ['Mesure isolement et contrôle connexions variateur principal', 'Measure insulation resistance and inspect main drive connections'],
      ['Nettoyage armoire puissance et contrôle capteurs fin de course', 'Clean power cabinet and check limit switch sensors'],
      ['Remplacement éléments filtrants retour et pression centrale hyd', 'Replace hydraulic return and pressure filter elements on main unit'],
      ['Vérification précharge accumulateurs et étanchéité distributeurs', 'Check accumulator precharge and directional valve tightness'],
      ['Inspection réfractaires soles et brûleurs zone de chauffe', 'Inspect hearth refractories and burners in heating zone'],
      ['Nettoyage récupérateur thermique et contrôle thermocouples', 'Clean thermal recuperator and check thermocouples'],
      ['Intervention de maintenance SH-ARRET', 'SH-ARRET maintenance work']
    ]);
    const JOB_REVERSE_TRANSLATIONS = new Map(
      [...JOB_TRANSLATIONS.entries()].map(([fr, en]) => [en.toLowerCase(), fr])
    );

    function translateJobLabel(text) {
      const str = String(text || '');
      const trimmed = str.trim();
      if (!trimmed) return str;
      if (appState.lang === 'en') {
        const direct = JOB_TRANSLATIONS.get(trimmed);
        if (direct) return str.replace(trimmed, direct);
        let out = trimmed;
        const phraseMap = [
          [/\bDépose\b/gi, 'Remove'],
          [/\bDémontage\b/gi, 'Disassembly of'],
          [/\bContrôle\b/gi, 'Inspection of'],
          [/\bVérification\b/gi, 'Verification of'],
          [/\bRemontage\b/gi, 'Reassembly'],
          [/\bSerrage\b/gi, 'Tightening'],
          [/\bRemplacement\b/gi, 'Replacement of'],
          [/\bInspection\b/gi, 'Inspection of'],
          [/\bNettoyage\b/gi, 'Cleaning of'],
          [/\bpaliers d’appui\b/gi, 'backup bearings'],
          [/\bcage dégrossisseuse\b/gi, 'roughing stand'],
          [/\balignement allonges\b/gi, 'spindle alignment'],
          [/\bcalage axial\b/gi, 'axial shimming'],
          [/\bcouple dynamométrique\b/gi, 'torque wrench'],
          [/\bisolement\b/gi, 'insulation'],
          [/\bconnexions variateur principal\b/gi, 'main drive connections'],
          [/\barmoire puissance\b/gi, 'power cabinet'],
          [/\bcapteurs fin de course\b/gi, 'limit switches'],
          [/\béléments filtrants\b/gi, 'filter elements'],
          [/\bcentrale hyd\b/gi, 'hydraulic unit'],
          [/\bprécharge accumulateurs\b/gi, 'accumulator precharge'],
          [/\bétanchéité distributeurs\b/gi, 'valve sealing'],
          [/\bréfractaires soles et brûleurs\b/gi, 'hearth refractories and burners'],
          [/\bzone de chauffe\b/gi, 'heating zone'],
          [/\brécupérateur thermique\b/gi, 'thermal recuperator'],
          [/\bthermocouples\b/gi, 'thermocouples']
        ];
        for (const [rx, rep] of phraseMap) {
          if (rx.test(out)) {
            out = out.replace(rx, rep);
          }
        }
        return out !== trimmed ? str.replace(trimmed, out) : str;
      } else {
        const rev = JOB_REVERSE_TRANSLATIONS.get(trimmed.toLowerCase());
        if (rev) return str.replace(trimmed, rev);
        return str;
      }
    }

    const PAIRS = `Total Travaux|Total Jobs
En cours|In Progress
Attente pièces|Waiting for Parts
Terminés|Completed
Avancement Moy.|Average Progress
Charge & Avancement par Section de Maintenance (Titre)|Workload & Progress by Maintenance Section
Aucun travail planifié.|No planned jobs.
+ Ajouter|+ Add
Planning →|Schedule →
PLANNING DES TRAVAUX DE LA MAINTENANCE DU LAMINOIR SH-ARRET|SH-ARRET ROLLING MILL MAINTENANCE WORK SCHEDULE
Section|Section
Travaux|Jobs
Équipe|Team
Heures|Hours
Prio|Priority
Statut|Status
Aucune intervention.|No work orders.
DÉMARRER|START WORK
TERMINER|FINISH WORK
Équipes SH-ARRET|SH-ARRET Teams
Mécaniciens & Spécialistes|Mechanics & Specialists
Sections de Maintenance (Titres)|Maintenance Sections (Titles)
Équipements Laminoir SH-ARRET|SH-ARRET Rolling Mill Equipment
Enregistrer|Save
Ajouter|Add
Supprimer|Delete
Enregistré.|Saved.
Aucun historique.|No history.
12 Rapports SH-ARRET|12 SH-ARRET Reports
Imprimer / PDF|Print / PDF
Sauvegarde & Restauration JSON|JSON Backup & Restore
Exporter JSON|Export JSON
Importer JSON|Import JSON
Synchronisation Distante JSON|Remote JSON Sync
Synchronisation automatique|Automatic sync
Enregistrer Sync|Save Sync
ADMIN ACTIF|ADMIN ACTIVE
LECTURE SEULE|READ ONLY
Mettre à jour|Update
Réservé Admin|Admin only
Début|Start
Fin|End
Stockage local IndexedDB avec diffusion inter-onglets BroadcastChannel.|Local IndexedDB storage with BroadcastChannel cross-tab sync.
Comptes & Mots de Passe — Director & Équipes (Bureau des Méthodes uniquement)|Accounts & Passwords — Director & Teams (Bureau des Méthodes only)
Sauvegarde JSON exportée.|JSON backup exported.
JSON importé avec succès.|JSON imported successfully.
Fichier JSON invalide.|Invalid JSON file.
Paramètres de sync enregistrés.|Sync settings saved.
Données synchronisées en temps réel.|Data synchronized in real time.
En attente / Hold|On Hold
Planifié|Planned
Terminé|Completed
Zone : —|Zone: —
Toutes Sections|All Sections
Tous Statuts|All Statuses
Du|From
Au|To
Réinitialiser|Reset
Tout effacer|Clear all
Travaux / Sous-titres|Jobs / Subtitles
+ Ajouter un travail|+ Add job
Observations|Observations
Modifier|Edit
Laisser vide ou choisir / saisir...|Leave blank or choose / type...
1. Synthèse Globale Arrêt SH-ARRET|1. SH-ARRET Shutdown Global Summary
Avancement global, répartition par section et taux de complétion.|Overall progress, breakdown by section, and completion rate.
2. Planning Complet des Travaux SH-ARRET|2. Complete SH-ARRET Work Schedule
Liste compacte des interventions, dates, durées et statuts.|Compact list of work orders, dates, durations, and statuses.
3. Travaux en Cours d’Exécution|3. Work in Progress
Interventions démarrées sur le terrain avec pourcentage d’avancement.|Field work orders currently started with completion percentage.
4. Bloquages — Attente Pièces (Waiting for Parts)|4. Blockages — Waiting for Parts
Travaux immobilisés en attente de pièces de rechange.|Work orders halted awaiting spare parts.
5. Travaux en Attente / Suspension (On Hold)|5. Work On Hold / Suspended
Interventions mises en pause ou nécessitant consignation.|Paused work orders or jobs requiring lockout/tagout.
6. Travaux Terminés|6. Completed Work
Liste des travaux achevés avec leur durée réelle.|List of finished jobs with their actual duration.
7. Interventions Clôturées (Terminées)|7. Closed Work Orders (Completed)
Liste des travaux achevés et validés de l’arrêt laminoir.|List of finished and validated rolling mill shutdown work orders.
8. Répartition par Section de Maintenance|8. Breakdown by Maintenance Section
Charge horaire et volume de tâches par section (Titre).|Hourly workload and task volume by section (Title).
9. Charge Équipes & Mécaniciens|9. Teams & Mechanics Workload
Affectation des équipes et mécaniciens par zone.|Assignment of teams and mechanics by zone.
10. Équipements Critiques & Zones|10. Critical Equipment & Zones
Interventions groupées par équipement et zone du laminoir.|Work orders grouped by rolling mill equipment and zone.
11. Heures Planifiées vs Avancement|11. Planned Hours vs. Progress
Analyse des heures estimées par section et statut.|Analysis of estimated hours by section and status.
12. Journal d’Historique Maintenance|12. Maintenance History Log
Trace des événements, modifications et observations de maintenance.|Audit trail of maintenance events, updates, and observations.`.split('\n').map((l) => l.split('|'));
    const DICT = new Map();
    PAIRS.forEach((p) => p.forEach((word) => DICT.set(word, p)));

    function translateText(raw) {
      const trimmed = raw.trim();
      if (!trimmed) return raw;
      const key = trimmed.replace(/\s+/g, ' ');
      const en = appState.lang === 'en';
      const pair = DICT.get(key);
      if (pair) return raw.replace(trimmed, () => pair[en ? 1 : 0]);
      if (en && /^Zone\s*:\s*/i.test(trimmed)) {
        return raw.replace(trimmed, trimmed.replace(/^Zone\s*:\s*/i, 'Zone: '));
      }
      if (!en && /^Zone\s*:\s*/i.test(trimmed)) {
        return raw.replace(trimmed, trimmed.replace(/^Zone\s*:\s*/i, 'Zone : '));
      }
      return raw;
    }

    function translateTree(root) {
      if (root.nodeType === 3) {
        if (root.parentElement?.closest('script, style, textarea, input, select, [contenteditable="true"]')) return;
        if (root.parentElement?.closest('[data-user]')) {
          const translatedJob = translateJobLabel(root.nodeValue);
          if (translatedJob !== root.nodeValue) root.nodeValue = translatedJob;
          return;
        }
        const next = translateText(root.nodeValue);
        if (next !== root.nodeValue) root.nodeValue = next;
        return;
      }
      if (root.nodeType !== 1) return;
      ['placeholder', 'aria-label', 'title'].forEach((a) => {
        if (root.hasAttribute(a)) root.setAttribute(a, translateText(root.getAttribute(a)));
      });
      root.childNodes.forEach(translateTree);
    }

    new MutationObserver((changes) => {
      document.documentElement.lang = appState.lang;
      changes.forEach((c) => c.addedNodes.forEach((node) => translateTree(node)));
    }).observe(document.body, { childList: true, subtree: true });

    // -------------------------------------------------------------------------
    // STARTUP
    // -------------------------------------------------------------------------
    window.addEventListener('DOMContentLoaded', async () => {
      setupBroadcastSync();
      const loaded = await loadFromIndexedDb();
      appState = normalizeAppState(loaded);
      await saveToIndexedDb(appState);
      activeUser = restoreSession();
      if (activeUser && activeUser.role === 'TEAM' && activeUser.section !== 'ALL') filterState.section = activeUser.section;
      renderApp();
    });
  </script>
</body>
</html>
