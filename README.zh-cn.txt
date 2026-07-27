# Quick-Jielong Mini Program
> QUICK-JIELONG

A simple and effective information collection tool using the "jielong" (sign-up list) format. Scan the QR code below to experience it immediately 😄. Open source addresses: [GitCode (Mainland China)](https://gitcode.com/ssrc0604hx/quick-jielong), [GitHub](https://github.com/0604hx/quick-jielong)

![小程序二维码](docs/imgs/qrcode.webp)

**📒 Blog Series**

* [Quick-Jielong | Design and Implementation of a Simple and Efficient WeChat Mini Program](https://blog.csdn.net/ssrc0604hx/article/details/145732357)
* [Quick-Jielong | How much does it cost for an individual developer to launch a WeChat Mini Program?](https://blog.csdn.net/ssrc0604hx/article/details/145733531)
* [Quick-Jielong | How to implement strict system control over user sign-up frequency](https://blog.csdn.net/ssrc0604hx/article/details/149934037)

**📷 Runtime Preview**

<table style="border: none;">
  <tr>
    <td style="border: none;"><img src="docs/imgs/screen01.webp" alt="截图01" width="220" /></td>
    <td style="border: none;"><img src="docs/imgs/screen02.webp" alt="截图02" width="220" /></td>
    <td style="border: none;"><img src="docs/imgs/screen03.webp" alt="截图03" width="220" /></td>
  </tr>
</table>

## 🧑‍💻 Development Notes

### 🛠️ Mini Program Adjustments

Mini program launch review was rejected: `Your mini program involves the posting/sharing/exchange of user-generated content, which falls under the social category. This category is not open to individual mini programs; it is suggested to apply for a corporate mini program.`

To address this issue, the following modifications were made:

- [x] Roles: Administrator (Dashboard), Publisher (Initiate sign-up)
- [x] Only authorized personnel can publish sign-ups
- [x] Homepage displays my sign-up records for the last 30 days (configurable)
- [x] Administrator menu buttons at the bottom of the homepage: Publish Sign-up, My Published, Dashboard
