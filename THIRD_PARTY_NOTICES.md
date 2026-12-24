# THIRD_PARTY_NOTICES & COPYRIGHT ATTRIBUTIONS — SwapWake

SwapWake release binaries for Android and iOS (`com.chris.swapwake`).
No GPL, LGPL, or AGPL components are linked or distributed in SwapWake release binaries.

## 1. First-Party Copyright, Original Audio Assets, Statutory Holiday Sources & Trademarks

### Application Copyright
Copyright (c) 2026 SwapWake (AomeiOS). All rights reserved.
Support contact: aomeios.support@gmail.com.

### Original Mathematically Synthesized Audio Waveforms
All built-in alarm and preview sounds - `default_penetrating_chime.wav`, `heavy_sleeper_pulse.wav`,
`nurse_gentle_crescendo.wav`, and the iOS in-memory `system_default` preview waveform - are 100%
original. They were synthesized locally and offline by `scripts/generate_alarm_sounds.py` (Python
standard library only) from pure sine and overtone envelopes, rendered as 16 kHz 16-bit PCM WAV.
Zero third-party music or sound samples. Zero cloud AI watermarks.

### Offline Statutory Public Holiday & Makeup Workday Rules (`v2026.2-OFFICIAL`)
The offline holiday and makeup-workday engine for eight regions (plus sub-jurisdictions) is a
clean-room implementation based solely on publicly promulgated statutory calendar rules and the
standard astronomical / Gregorian computus algorithms (Meeus/Jones/Butcher computus for Easter):
- `TW`: 行政院人事行政總處 (DGPA) 政府行政機關辦公日曆表與《紀念日及節日實施條例》.
- `JP`: 日本內閣府 (Cabinet Office)「国民の祝日に関する法律」(including equinox estimation, 振替休日, 国民の休日).
- `US`: United States federal statutory holidays (5 U.S.C. § 6103 / U.S. OPM observance rules).
- `CA`: Canada Labour Code Part III federal public holidays.
- `UK` (including `UK_SCT`, `UK_NIR`): Banking and Financial Dealings Act 1971 and GOV.UK published
  bank-holiday rules (Open Government Licence v3.0).
- `AU` (including `AU_NSW`, `AU_VIC`, `AU_QLD`, `AU_WA`, `AU_SA`, `AU_TAS`, `AU_ACT`, `AU_NT`):
  Fair Work Act 2009 National Employment Standards and state/territory public-holiday statutes.
- `NZ`: Holidays Act 2003 and Te Kāhui o Matariki Public Holiday Act 2022 Schedule 1.
- `SG`: Holidays Act 1998 and Ministry of Manpower (MOM) gazetted public holidays.

### Platform Trademarks & Non-Affiliation Disclaimer
Apple, App Store, iPhone, iPad, iOS, AlarmKit, WidgetKit, and StoreKit are trademarks of Apple Inc.,
registered in the U.S. and other countries and regions. Android and Google Play are trademarks of
Google LLC. SwapWake is an independent product and is not affiliated with, sponsored by, or endorsed
by Apple Inc. or Google LLC.

## 2. Third-Party & Open-Source Component Attributions and Upstream NOTICE

### Kotlin Standard Library & Kotlin Multiplatform (KMP) Runtime (Android & iOS)
- Components: `org.jetbrains.kotlin:kotlin-stdlib:2.2.10`, `org.jetbrains.kotlinx:kotlinx-coroutines-core` / `kotlinx-coroutines-android:1.10.2`, `org.jetbrains.kotlinx:kotlinx-datetime:0.6.2`, `org.jetbrains.kotlinx:kotlinx-serialization-core` / `kotlinx-serialization-json:1.8.1`, `org.jetbrains.kotlinx:atomicfu:0.26.1` (AAR display name `kotlinx_atomicfu`), `org.jetbrains:annotations:23.0.0`
- Copyright: Copyright (c) 2010-2026 JetBrains s.r.o. and Kotlin Programming Language contributors.
- License: Apache License, Version 2.0

### Android Jetpack, Jetpack Compose & Material 3 Runtime (Android)
- Components: `androidx.compose.*` (Compose BOM `2026.02.01` / `1.10.4`), `androidx.compose.material3:material3:1.4.0`, `androidx.activity:activity-compose:1.8.2`, `androidx.core:core-ktx:1.16.0`, `androidx.lifecycle:*:2.9.4`, `androidx.fragment:fragment-ktx:1.8.2`, `androidx.savedstate:*:1.3.2`, `androidx.window:*:1.5.0`, `androidx.collection:*:1.5.0`, `androidx.annotation:*:1.9.1`, `androidx.profileinstaller:profileinstaller:1.4.0`, `androidx.emoji2:emoji2:1.4.0`, `androidx.transition:transition:1.6.0`, `androidx.documentfile:documentfile:1.0.0`, `androidx.concurrent:concurrent-futures:1.1.0`, `androidx.startup:startup-runtime:1.1.1`, `androidx.tracing:tracing:1.2.0`, `androidx.graphics:graphics-path:1.0.1`, and transitive AndroidX modules
- Copyright: Copyright (c) The Android Open Source Project / Google LLC.
- License: Apache License, Version 2.0

### Google Play Billing Library & Play Services Base Client Interfaces (Android)
- Components: `com.android.billingclient:billing` / `billing-ktx:8.3.0`, and transitive base interfaces `com.google.android.gms:play-services-base`, `play-services-basement`, `play-services-tasks`, `play-services-location`, `play-services-places-placereport`
- Copyright: Copyright (c) Google LLC.
- License: Android Software Development Kit License Agreement (embedded permissive open-source runtime and compile-time annotation components are attributed below).

### Google Android DataTransport, Firebase Encoders & Guava ListenableFuture (Android, via Google Play Billing)
- Components: `com.google.android.datatransport:transport-api:3.0.0` / `transport-runtime:3.1.8` / `transport-backend-cct:3.1.8`, `com.google.firebase:firebase-encoders*`, `com.google.guava:listenablefuture:1.0`, and Apache-2.0 interfaces (Error Prone / J2ObjC / SafeParcelable / FlatBuffers)
- Copyright: Copyright (c) Google LLC / The Guava Authors.
- License: Apache License, Version 2.0

### Jakarta Inject, JSR-330, JSpecify & FindBugs JSR-305 Annotations (Android, transitive annotations)
- `jakarta.inject:jakarta.inject-api` - Copyright: Eclipse Jakarta Dependency Injection project. License: Apache License, Version 2.0. NOTICE: This content is produced and maintained by the Eclipse Jakarta Dependency Injection project (https://projects.eclipse.org/projects/ee4j.atinject).
- `javax.inject:javax.inject:1` (JSR-330 Expert Group) - License: Apache License, Version 2.0
- `org.jspecify:jspecify:1.0.0` (The JSpecify Authors) - License: Apache License, Version 2.0
- `com.google.code.findbugs:jsr305` (JSR305 expert group) - License: BSD 3-Clause / Apache License, Version 2.0

### Protocol Buffers Runtime (Android, transitive via Google Play Billing)
- Copyright: Copyright (c) 2008, Google Inc. All rights reserved.
- License: BSD 3-Clause License

### Animal Sniffer & Checker Framework Annotations (Android, embedded annotations)
- License: MIT License

### Apple iOS / iPadOS System SDK Frameworks (iOS)
- Frameworks: `SwiftUI`, `AlarmKit` (weak-linked on iOS 26+), `ActivityKit`, `AppIntents`, `BackgroundTasks`, `StoreKit`, `WidgetKit`, `MetricKit`, `AVFoundation`, `UserNotifications`
- Dynamically linked system frameworks under the Apple SDK license and the [Apple Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/).

## 3. Protocol Buffers BSD 3-Clause License (full text)
```
Copyright (c) 2008, Google Inc. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

    * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
    * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
    * Neither the name of Google Inc. nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## 4. MIT License — Animal Sniffer & Checker Framework Annotations (full text)
```
Animal Sniffer Annotations
Copyright (c) 2008 Kohsuke Kawaguchi and codehaus.org

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

Checker Framework Annotations
Copyright various authors. Distributed under the MIT License.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 5. Apache License, Version 2.0, January 2004 (full text)
```
Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```
