# How to contact the TSC:

If you would like to discuss or give feedback to TSC, you can reach out to us in multiple ways:

1. Email: you can send the email with tag [tc][topic] to <tsc@openv2x.org>.
2. Weekly meeting: The TSC conduct a weekly meeting every Thursday 14:00 UTC+8
3. Ping us @OpenV2X社区助手 in the community wechat group.

# Weekly Meeting - 20220808

## 1. TSC Meetings:
- We had this week's meeting on 11 August.
- Next TC weekly meeting will be on 18 August Thursday at 14:00 UTC+8, feel free to mail your interested topics to [tsc@openv2x.org](mailto:tsc@openv2x.org) with tag with tag [tc][topic] (mail group on the way), or @OpenV2X社区助手 in the community wechat group.

## 2. What we completed this week:
1. Provide detailed instruction manual docs
2. Development docs for edgeview & roadmocker & basic components
3. Analyze video stream

## 3. Activities In progress:
1. Decide to use different drivers to adapt different RSU devices
2. Development docs for Installation scripts

## 4. Wish list:
1. TCP Service to save / proxy video stream

# Weekly Meeting - 20220804

## 1. TSC Meetings:

- We had this week's meeting on 04 August.
- Next TC weekly meeting will be on 11 August Thursday at 14:00 UTC+8, feel free to mail your interested topics to <tsc@openv2x.org> with tag with tag [tc][topic] (mail group on the way), or @OpenV2X社区助手 in the community wechat group.

## 2. What we completed this week:

1. Albany testing & will release Albany version
1. Development docs for dandelion & centerview
1. Finish CD workflows with github actions

## 3. Activities In progress:

1. Development docs for cerebrum / edgeview / roadmocker
1. Consider how to adapt different RSU devices

## 4. Wish list:

1. TCP Service to save / analyze / proxy video stream

# Weekly Meeting - 20220728

## 1. TSC Meetings:

- We had this week's meeting on 28 July.
- Next TC weekly meeting will be on 4 August Thursday at 14:00 UTC+8, feel free to mail your interested topics to <tsc@openv2x.org> with tag with tag [tc][topic] (mail group on the way), or @OpenV2X社区助手 in the community wechat group.

## 2. What we completed this week:

1. Add commitlint/dprint/sync2gitee/unittest... github action workflows
1. Create project to show issue board <https://github.com/orgs/open-v2x/projects/3/>
1. Refact all-in-one installation scripts, add "set -e" <https://github.com/open-v2x/docs/pull/11> & connect service with 127.0.0.1 rather than external IP <https://github.com/open-v2x/docs/issues/10>
1. [Albany] Fix bug cerebrum startup crash <https://github.com/open-v2x/cerebrum/issues/18>
1. Docs EN->CN, & bug fix: <https://github.com/open-v2x/docs/issues/2>

## 3. Activities In progress:

1. Albany testing & will release Albany version on 31 July
1. User guide: en -> cn

## 4. Wish list:

1. Development Guide
1. Move wish list to [project issue dashboard](https://github.com/orgs/open-v2x/projects/3/)

# Weekly Meeting - 20220721

## 1. TSC Meetings:

- We had this week's meeting on 21th July.
- Next TC weekly meeting will be on 28 July Thursday at 14:00 UTC+8, feel free to mail your interested topics to <tsc@openv2x.org> with tag with tag [tc][topic] (mail group on the way), or @OpenV2X社区助手 in the community wechat group.

## 2. What we completed this week:

- Add governance repo: [project list / tsc-member list / PTL etc](https://github.com/open-v2x/governance/tree/master/reference)
- Created albany branches for each repo, as the first release preparation
- Config github actions which used for gating & CI

## 3. Activities In progress:

### 3.1 List feature backlogs

- Users can find cameras from central portal, & see the video stream by click the camera icon
- Roadside equipments can report CPU/Memory usage during reporting its running status
- etc...

### 3.2 Release the first version: Albany

- github actions: gating / CI / CD
- full testing & user guide documents update

### 3.3 CN documents map to EN docs

- installation
- user guide
- trouble shooting
- development
- etc...

## 4. Wish list:

### 4.1 Github auto sync to gitee

- github actions 

### 4.2 PTI framework

- Project Testing Interface