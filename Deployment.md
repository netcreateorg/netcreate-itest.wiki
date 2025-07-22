Deployment is not officially supported on DigitalOcean (for security reasons), but it is possible.

## Deploying `nc-multiplex` to DigitalOcean

See [Running `nc-multiplex` on DigitalOcean](https://github.com/netcreateorg/nc-multiplex/wiki) for instructions setting up a droplet by hand.


## CI/CD via Terraform and Ansible

> [!NOTE]
> Use this method if you need SSL support.

This manual setup process has been semi-automated.  The "easiest" way to manage a fleet of Net.Create droplets is to use Terraform and Ansible.

See the following private repos for details on how to define and provision a fleet of DigitalOcean droplets with `nc-multiplex` and `netcreate-itest`.
- [`nc-terraform-cloud-mgr`](https://github.com/netcreateorg/nc-terraform-cloud-mgr/)
- [`nc-app-config`](https://github.com/netcreateorg/nc-app-config/)



## Capacity / Load Test

We have some anecdotal data about server capacity.

### Active Users: 75 - 100
 
It sounds like in prior pilots, we've been able to run 75-100 users.  (This is even before we've optimized).  I would take this to mean:
- A single droplet can probably support 2 or 3 classrooms simultaneously (assuming 20 students per classroom)

Kalani says:
> - The largest class I’ve run on a **personal laptop** is 150. We asked the students to do data entry in pairs, but they didn’t listen, so it was probably **100 active data-entry users** and **25-30 passive users** who were looking at the data but not doing data entry. 
> - DO servers have supported **75 active users**.

### Active Graphs: 3???

We don't have solid data on number of simultaneous graphs.  It's common to have 5 or 6 loaded graphs on `nc-multiplex` though not all of them are being actively used.

Joshua says:
> Sometimes up to 10-20 [users] on a single network if we are in a classroom, and this year we have had up to 2 classrooms at once on different networks. That continues to seem fine and is definitely ideal.
 
Kalani says:
> I’ve run **3 simultaneous networks** on the same DO instance with **5-15 active users** each during workshops.