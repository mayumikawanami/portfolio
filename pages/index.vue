<template>
  <div class="font-sans font-bold">
    <!-- Navigation -->
    <nav
      class="fixed top-0 w-full bg-white/90 backdrop-blur-sm border-b border-gray-100 z-50"
    >
      <div
        class="max-w-7xl text-xl mx-auto px-4 sm:px-6 sm:px-8 py-4 flex items-center justify-between"
      >
        <!-- ロゴやタイトル（必要なら追加） -->
        <div class="flex items-center">
          <!-- ここにロゴやサイト名を入れてもOK -->
        </div>
        <!-- ハンバーガーメニュー（モバイルのみ表示） -->
        <button
          class="sm:hidden flex items-center px-3 py-2 border rounded text-gray-600 border-gray-300 hover:text-gray-900 hover:border-gray-400 focus:outline-none"
          @click="navOpen = !navOpen"
          aria-label="メニューを開く"
        >
          <svg
            class="h-6 w-6"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M4 6h16M4 12h16M4 18h16"
            />
          </svg>
        </button>
        <!-- ナビゲーションリスト -->
        <ul class="hidden sm:flex justify-end space-x-8 text-base font-medium">
          <li>
            <a href="#hero" class="text-gray-600 hover:text-gray-900 transition"
              >Top</a
            >
          </li>
          <li>
            <a
              href="#profile"
              class="text-gray-600 hover:text-gray-900 transition"
              >Profile</a
            >
          </li>
          <li>
            <a
              href="#works"
              class="text-gray-600 hover:text-gray-900 transition"
              >Works</a
            >
          </li>
          <li>
            <a
              href="#skills"
              class="text-gray-600 hover:text-gray-900 transition"
              >Skills</a
            >
          </li>
          <li>
            <a
              href="#contact"
              class="text-gray-600 hover:text-gray-900 transition"
              >Contact</a
            >
          </li>
        </ul>
      </div>
      <!-- モバイル用メニュー -->
      <transition name="fade">
        <div
          v-if="navOpen"
          class="md:hidden bg-white/95 border-t border-gray-100 px-4 pb-4 pt-2 shadow z-50"
        >
          <ul class="flex flex-col space-y-2 text-base font-medium">
            <li>
              <a
                href="#hero"
                class="block text-gray-600 hover:text-gray-900 transition"
                @click="navOpen = false"
                >Top</a
              >
            </li>
            <li>
              <a
                href="#profile"
                class="block text-gray-600 hover:text-gray-900 transition"
                @click="navOpen = false"
                >Profile</a
              >
            </li>
            <li>
              <a
                href="#works"
                class="block text-gray-600 hover:text-gray-900 transition"
                @click="navOpen = false"
                >Works</a
              >
            </li>
            <li>
              <a
                href="#skills"
                class="block text-gray-600 hover:text-gray-900 transition"
                @click="navOpen = false"
                >Skills</a
              >
            </li>
            <li>
              <a
                href="#contact"
                class="block text-gray-600 hover:text-gray-900 transition"
                @click="navOpen = false"
                >Contact</a
              >
            </li>
          </ul>
        </div>
      </transition>
    </nav>

    <!-- Hero セクション -->
    <section
      id="hero"
      class="bg-[repeating-linear-gradient(135deg,_#f3f4f6_0px,_#f3f4f6_10px,_#e0e7ef_10px,_#e0e7ef_20px)] min-h-screen flex items-center justify-center"
    >
      <div class="text-center max-w-5xl mx-auto px-6">
        <h1 class="text-6xl font-bold text-gray-900 mb-6 tracking-tight">
          Kawanami Mayumi's portfolio
        </h1>
        <p class="text-3xl text-gray-600 mb-8 leading-relaxed">Web Engineer</p>
        <a
          href="#profile"
          class="inline-flex items-center px-8 py-4 bg-gray-900 text-white rounded-full font-medium hover:bg-gray-800 transition-colors"
        >
          詳しく見る
          <svg
            class="ml-2 w-5 h-5"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M19 9l-7 7-7-7"
            ></path>
          </svg>
        </a>
      </div>
    </section>

    <!-- About セクション -->
    <section
      id="profile"
      class="py-24 bg-gradient-to-br from-gray-50 to-white min-h-screen flex items-center justify-center"
    >
      <div class="max-w-5xl mx-auto px-4 sm:px-8 md:px-12 lg:px-20">
        <div class="text-center mb-16">
          <h2 class="text-4xl font-bold text-gray-900 mb-4">Profile</h2>
          <div class="w-24 h-1 bg-gray-900 mx-auto"></div>
        </div>
        <div class="grid md:grid-cols-1 gap-16 items-start">
          <div>
            <h3 class="text-xl font-semibold text-gray-900 mb-6 text-center">
              自己紹介
            </h3>
            <div class="text-xl font-light flex flex-col items-center">
              <img
                src="/images/my-avatar.png"
                alt="My Avatar"
                class="w-32 h-32 md:w-40 md:h-40 rounded-full mb-6 shadow-lg object-cover"
              />
              <p
                class="text-gray-600 leading-relaxed mb-5 text-base md:text-lg lg:text-xl"
              >
                はじめまして、川南真弓と申します。
              </p>
              <p
                class="text-gray-600 leading-relaxed mb-5 text-base md:text-lg lg:text-xl"
              >
                異業種で約20年の社会人経験を経てWebアプリケーション開発を学び、2024年10月よりフリーランスWebエンジニアとして活動しております。
              </p>
              <p
                class="text-gray-600 leading-relaxed mb-5 text-base md:text-lg lg:text-xl"
              >
                Laravel、Vue.js（Nuxt.js）、TypeScriptを中心に、Webシステムの機能追加・改修、API開発、不具合調査など、フロントエンド・バックエンドの両面でチーム開発を経験してきました。
              </p>
              <p
                class="text-gray-600 leading-relaxed mb-5 text-base md:text-lg lg:text-xl"
              >
                現在は、Claude CodeやCodexなどのAIツールを活用した開発や、AIサービス・WebアプリケーションのQA業務にも携わっております。
              </p>
              <p
                class="text-gray-600 leading-relaxed mb-5 text-base md:text-lg lg:text-xl"
              >
                前職での品質管理経験を活かし、正確性や品質を意識した業務遂行と、丁寧なコミュニケーションを大切にしています。
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="works" class="py-24 bg-gray-50">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 md:px-8">
        <div class="text-center mb-10 md:mb-16">
          <h2 class="text-4xl font-bold text-gray-900 mb-4">Works</h2>
          <div class="w-24 h-1 bg-gray-900 mx-auto"></div>
        </div>
        <div class="mb-16">
          <div
            class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6 md:gap-8"
          >
            <div
              v-for="(work, i) in works"
              :key="work.title"
              class="bg-white rounded-xl shadow-sm border border-gray-100 p-4 hover:shadow-lg transition-all duration-300 flex flex-col items-center"
            >
              <div
                class="h-40 w-full sm:h-48 md:h-56 flex items-center justify-center mb-4 md:mb-6 overflow-hidden rounded-lg bg-gradient-to-br from-blue-50 to-indigo-100"
              >
                <img
                  :src="
                    getImagePath(work.mainImg?.[0] || work.images?.[0] || '')
                  "
                  class="object-cover h-full w-full"
                  alt="work image"
                />
              </div>
              <span
                class="text-xs bg-gray-100 text-gray-700 rounded px-2 py-1 mb-2 block md:inline-block text-center"
              >
                {{ work.type }}
              </span>
              <h4
                class="text-lg md:text-xl font-semibold text-gray-900 mb-4 md:mb-6 text-center break-words"
              >
                {{ work.title }}
              </h4>
              <button
                onmouseover="this.style.backgroundColor='rgb(102, 180, 164)'"
                onmouseout="this.style.backgroundColor='rgb(121, 198, 182)'"
                style="background-color: rgb(121, 198, 182)"
                class="px-4 py-2 md:px-6 md:py-2 text-sm md:text-base text-white rounded-full shadow transition font-semibold flex items-center gap-2 cursor-pointer w-full md:w-auto justify-center"
                @click="openModal(i)"
              >
                <svg
                  class="w-5 h-5"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M17 8l4 4m0 0l-4 4m4-4H3"
                  />
                </svg>
                詳細を見る
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- モーダル -->
      <div
        v-if="modalOpen"
        class="fixed inset-0 bg-black/50 flex items-center justify-center z-50"
      >
        <div
          class="bg-white rounded-2xl shadow-2xl max-w-5xl w-full mx-4 relative animate-fadeIn max-h-[85vh] flex flex-col overflow-hidden"
          style="top: 5%"
        >
          <button
            @click="closeModal"
            class="absolute top-4 right-4 z-10 w-10 h-10 rounded-full bg-gray-100 hover:bg-gray-200 flex items-center justify-center shadow transition"
          >
            <svg
              class="w-6 h-6 text-gray-600"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M6 18L18 6M6 6l12 12"
              />
            </svg>
          </button>
          <div class="overflow-y-auto p-8">
          <div class="md:flex gap-8">
            <div class="md:w-2/5 mb-8 md:mb-0">
              <h4 class="text-2xl font-bold mb-4 text-center">
                {{ modalWork.title }}
              </h4>
              <p class="whitespace-pre-line text-gray-700 mb-4">
                {{ modalWork.detail }}
              </p>
              <div class="space-y-2 mb-4">
                <a
                  v-if="modalWork.demo"
                  :href="modalWork.demo"
                  target="_blank"
                  class="inline-flex items-center text-blue-600 hover:underline"
                >
                  <svg
                    class="w-5 h-5 mr-1"
                    fill="none"
                    stroke="currentColor"
                    viewBox="0 0 24 24"
                  >
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      d="M15 10l4.553 2.276A2 2 0 0121 14.03V17a2 2 0 01-2 2H5a2 2 0 01-2-2v-2.97a2 2 0 01.447-1.254L8 10"
                    />
                  </svg>
                  Demo
                </a>
                <a
                  v-if="modalWork.github"
                  :href="modalWork.github"
                  target="_blank"
                  class="inline-flex items-center text-gray-800 hover:underline"
                >
                  <svg
                    class="w-5 h-5 ml-12"
                    fill="currentColor"
                    viewBox="0 0 24 24"
                  >
                    <path
                      d="M12 0C5.373 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.565 21.8 24 17.303 24 12c0-6.627-5.373-12-12-12z"
                    />
                  </svg>
                  GitHub
                </a>
              </div>
              <h5 class="font-semibold mb-2 mt-6">
                {{ modalWork.techsLabel || "使用技術など" }}
              </h5>
              <div class="flex flex-wrap gap-2 mb-2">
                <span
                  v-for="tech in modalWork.techs
                    .split(',')
                    .map((t) => t.trim())"
                  :key="tech"
                  :class="tagClass(tech)"
                  >{{ tech }}</span
                >
              </div>
              <template v-if="modalWork.projectTechs">
                <h5 class="font-semibold mb-2 mt-6">プロジェクトの使用技術</h5>
                <div class="flex flex-wrap gap-2 mb-2">
                  <span
                    v-for="tech in modalWork.projectTechs
                      .split(',')
                      .map((t) => t.trim())"
                    :key="tech"
                    :class="tagClass(tech)"
                    >{{ tech }}</span
                  >
                </div>
              </template>
            </div>

            <div class="md:w-3/5">
              <div class="flex flex-wrap gap-2 mb-4">
                <img
                  v-for="img in modalWork.images"
                  :key="img"
                  :src="getImagePath(img)"
                  class="w-20 h-14 object-cover rounded shadow cursor-pointer border-2 border-transparent hover:border-blue-400 transition"
                  @click="mainImage = getImagePath(img)"
                />
              </div>
              <div class="rounded-lg overflow-hidden shadow-lg">
                <img :src="mainImage" class="w-full object-cover" />
              </div>
            </div>
          </div>
          </div>
        </div>
      </div>
    </section>

    <section id="skills" class="py-24 bg-white">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 md:px-8">
        <div class="text-center mb-10 md:mb-16">
          <h2 class="text-4xl font-bold text-gray-900 mb-4">Skills</h2>
          <div class="w-24 h-1 bg-gray-900 mx-auto"></div>
        </div>
        <p
          class="text-gray-600 mb-8 md:mb-10 mx-2 md:mx-14 text-base md:text-xl font-light leading-loose"
        >
          各スキルは、個人開発や小規模プロジェクトでの活用経験があります。
          基本的な実装や修正対応が可能で、今後は実務経験を通じて応用力をさらに高めていきたいと考えています。
        </p>
        <div class="grid grid-cols-1 gap-10 md:gap-16 items-center">
          <div>
            <div class="space-y-6 md:space-y-8">
              <div
                class="border-3 border-gray-300 rounded-lg px-4 md:px-15 py-6 shadow-sm bg-white"
              >
                <h3 class="text-lg md:text-xl text-gray-800 mb-2 text-center">
                  フロントエンド
                </h3>
                <div class="space-y-3 md:space-y-4">
                  <!-- HTML / CSS -->
                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">HTML / CSS</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>

                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">Tailwind CSS</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>

                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">JavaScript</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>

                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">TypeScript</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>

                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">Vue.js</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>

                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">Nuxt.js</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>
                </div>
              </div>

              <div
                class="border-3 border-gray-300 rounded-lg px-4 md:px-15 py-6 shadow-sm bg-white"
              >
                <h3 class="text-xl text-gray-800 mb-2 text-center">
                  バックエンド
                </h3>
                <div class="space-y-4">
                  <!-- PHP -->
                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">PHP</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>

                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">Laravel</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>

                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">Firebase</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>

                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">Google Apps Script (GAS)</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>
                </div>
              </div>

              <div
                class="border-3 border-gray-300 rounded-lg px-4 md:px-15 py-6 shadow-sm bg-white"
              >
                <h3 class="text-xl text-gray-800 mb-2 text-center">
                  インフラ・データベース
                </h3>
                <div class="space-y-4">
                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">Docker</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>

                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">AWS（EC2/S3/RDSなど）</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>

                  <div class="flex justify-between items-center">
                    <span class="text-gray-700">MySQL</span>
                    <div class="flex space-x-1">
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div
                        class="w-4 h-4 rounded-sm"
                        style="background-color: rgb(121, 198, 182)"
                      ></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                      <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    </div>
                  </div>
                </div>
              </div>

              <div
                class="border-3 border-gray-300 rounded-lg px-4 md:px-15 py-6 shadow-sm bg-white"
              >
                <h3 class="text-xl text-gray-800 mb-2 text-center">
                  開発ツール
                </h3>
                <div class="flex justify-between items-center">
                  <span class="text-gray-700">Git / GitHub</span>
                  <div class="flex space-x-1">
                    <div
                      class="w-4 h-4 rounded-sm"
                      style="background-color: rgb(121, 198, 182)"
                    ></div>
                    <div
                      class="w-4 h-4 rounded-sm"
                      style="background-color: rgb(121, 198, 182)"
                    ></div>
                    <div
                      class="w-4 h-4 rounded-sm"
                      style="background-color: rgb(121, 198, 182)"
                    ></div>
                    <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                    <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
        <div class="my-10">
          <ul class="space-y-3 text-gray-700 font-light">
            <li class="flex items-start space-x-3">
              <div class="flex space-x-1 mt-1">
                <div
                  class="w-4 h-4 rounded-sm"
                  style="background-color: rgb(121, 198, 182)"
                ></div>
                <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
              </div>
              <p>
                基本的な使用方法を理解しており、簡単なコードの実装や修正ができる。
              </p>
            </li>
            <li class="flex items-start space-x-3">
              <div class="flex space-x-1 mt-1">
                <div
                  class="w-4 h-4 rounded-sm"
                  style="background-color: rgb(121, 198, 182)"
                ></div>
                <div
                  class="w-4 h-4 rounded-sm"
                  style="background-color: rgb(121, 198, 182)"
                ></div>
                <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
              </div>
              <p>
                実務や個人開発で複数回使用経験があり、実装対応は可能だが、さらなる習熟を進めている。
              </p>
            </li>
            <li class="flex items-start space-x-3">
              <div class="flex space-x-1 mt-1">
                <div
                  class="w-4 h-4 rounded-sm"
                  style="background-color: rgb(121, 198, 182)"
                ></div>
                <div
                  class="w-4 h-4 rounded-sm"
                  style="background-color: rgb(121, 198, 182)"
                ></div>
                <div
                  class="w-4 h-4 rounded-sm"
                  style="background-color: rgb(121, 198, 182)"
                ></div>
                <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
                <div class="w-4 h-4 bg-gray-200 rounded-sm"></div>
              </div>
              <p>
                実務レベルで自由に使いこなせ、要件に応じて設計・最適化ができる。
              </p>
            </li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Contact セクション -->
    <section id="contact" class="py-24 bg-gray-50">
      <div class="max-w-2xl mx-auto px-6">
        <h2 class="text-4xl font-bold text-gray-900 mb-4 text-center">
          Contact
        </h2>
        <div class="w-24 h-1 bg-gray-900 mx-auto"></div>
        <div class="my-10 text-center text-gray-700 leading-relaxed space-y-2">
          <p>どんな些細なことでも構いません。ご縁がありましたら嬉しいです。</p>
          <p>お気軽にご連絡ください。</p>
        </div>
        <ContactForm />
        <div class="flex justify-center space-x-6">
          <!-- <a
            href="https://github.com/"
            target="_blank"
            class="w-12 h-12 bg-gray-900 rounded-full flex items-center justify-center text-white hover:bg-gray-800 transition"
          >
            <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
              <path
                d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"
              />
            </svg>
          </a> -->
          <!-- <a
            href="mailto:test@gmail.com"
            class="w-12 h-12 bg-gray-900 rounded-full flex items-center justify-center text-white hover:bg-gray-800 transition"
          >
            <svg
              class="w-6 h-6"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M3 8l7.89 4.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
              />
            </svg>
          </a> -->
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white text-center py-8">
      <p class="text-gray-400">&copy; 2025 Mayumi Kawanami</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";

const config = useRuntimeConfig();
const baseURL = config.public.app.baseURL;
// console.log("baseURL:", baseURL);

const works = [
  {
    type: "個人開発",
    title: "ポートフォリオサイト",
    mainImg: ["/images/portfolio1.png"],
    detail:
      "こちらのポートフォリオサイトです。Nuxt 3とTailwind CSSを使って制作しました。\n\n" +
      "自分の制作物やスキルがわかりやすく伝わるように、シンプルな構成を意識しました。初めてのポートフォリオ制作だったため、Nuxt 3の基本的な構造やTailwind CSSでのレイアウト調整など、一つ一つ学びながら実装しました。\n\n" +
      "特に、見やすさやスマホ対応を意識しながら、自分らしさが出せるようなデザインを心がけました。まだ改善点もありますが、これまでの学びの成果をまとめたものになっています。",
    tags: ["Nuxt 3", "Tailwind CSS", "TypeScript", "GitHub"],
    techs: "Nuxt 3, Tailwind CSS, TypeScript, GitHub",
    demo: "",
    github: "",
    images: ["/images/portfolio1.png"],
  },
  {
    type: "個人開発",
    title: "食事診断ツール",
    mainImg: ["/images/meal1.png"],
    detail:
      "子どもの食事傾向を可視化し、集客や販促活動に役立てるマーケティング分析のためのWeb診断ツールを、クライアントからの依頼により個人開発しました。\n\n" +
      "アンケート形式で回答を取得し、スコア計算・レーダーチャート表示・Googleフォームへの自動送信・回答履歴の保存までを一連の流れで実装しました。\n\n" +
      "\n",
    tags: ["Nuxt.js", "JavaScript", "GAS", "Firebase", "GitHub"],
    techs: "Nuxt.js, JavaScript,GAS, Firebase, GitHub",
    demo: "https://nutrition-check.online/DietarySurveyPlusTestTest",
    github: "",
    images: [
      "/images/meal1.png",
      "/images/meal2.png",
      "/images/meal3.png",
      "/images/meal4.png",
    ],
  },
  {
    type: "個人開発",
    title: "飲食店予約アプリ",
    mainImg: ["/images/reserve1.png"],
    detail:
      "LaravelとMySQLを用いて、飲食店の検索〜予約〜口コミ投稿までを一括で管理できるアプリを個人開発しました。\n\n" +
      "ユーザー・店舗・管理者の3権限に対応し、それぞれの立場に応じた画面・機能を実装しています。予約登録・QRコード確認・口コミ投稿・CSVインポート・決済処理など、実用性を意識した設計に取り組みました。\n\n" +
      "Docker上で環境構築を行い、AWS（EC2/S3）を利用して本番デプロイも経験。Laravelの認証・リレーション・Bladeテンプレートの活用を通じて、Webアプリ開発の全体像を実践的に学びました。",
    tags: ["PHP", "Laravel", "MySQL", "Docker", "AWS", "GitHub"],
    techs: "PHP,Laravel, MySQL, Docker, AWS, GitHub",
    demo: "https://mayumi-k.main.jp/restaurant/",
    github: "",
    images: [
      "/images/reserve2.png",
      "/images/reserve1.png",
      "/images/reserve7.png",
      "/images/reserve3.png",
      "/images/reserve4.png",
      "/images/reserve5.png",
      "/images/reserve6.png",
    ],
  },
  {
    type: "個人開発",
    title: "勤怠管理アプリ",
    mainImg: ["/images/attendance2.png"],
    detail:
      "LaravelとMySQLを用いて、勤務開始・終了や休憩時間を記録・集計できる勤怠管理アプリを個人開発しました。\n\n" +
      "会員登録・ログイン・メール認証を備えたユーザー認証機能や、勤怠データの一覧表示・ページネーションにも対応しています。\n\n" +
      "Dockerを使って開発環境を構築し、保守性を意識したMVC設計やバリデーションの実装など、業務向けWebアプリ開発の基本を習得しました。",
    tags: ["PHP", "Laravel", "MySQL", "Docker", "GitHub"],
    techs: "PHP,Laravel, MySQL, Docker, GitHub",
    demo: "https://mayumi-k.main.jp/kintai/",
    github: "",
    images: [
      "/images/attendance1.png",
      "/images/attendance2.png",
      "/images/attendance3.png",
      "/images/attendance4.png",
      "/images/attendance5.png",
    ],
  },
  {
    type: "チーム開発",
    title: "教育系SaaS管理画面",
    mainImg: ["/images/team.png"],
    detail:
      "学習塾やスクール向けの教育系SaaSのチーム開発に参加し、Nuxt.jsとLaravelを用いた管理画面の機能追加・改修を担当しました。\n\n" +
      "主にカレンダー機能の実装・改修、請求書PDF出力機能の実装、CSV出力機能の改修、APIの追加・改修などを行いました。\n\n" +
      "旧管理画面から新管理画面への機能移行にも携わり、契約管理や請求管理などの機能を実装しました。\n\n" +
      "Dockerで構築された開発環境でGit・Bitbucketを用いてチーム連携し、既存機能への影響や保守性を意識しながら、不具合調査、動作確認、コードレビュー対応などに取り組みました。",
    tags: [
      "PHP",
      "Laravel",
      "Vue.js",
      "Nuxt.js",
      "TypeScript",
      "Vuetify",
      "Docker",
      "Git",
      "Bitbucket",
    ],
    techs:
      "PHP, Laravel, Vue.js, Nuxt.js, TypeScript, Vuetify, Docker, Git, Bitbucket",
    demo: "",
    github: "",
    images: ["/images/team.png"],
  },
  {
    type: "チーム開発",
    title: "AIサービス・Webアプリケーションの開発・QA",
    mainImg: ["/images/team.png"],
    detail:
      "生成AIを活用した複数のWebアプリケーションおよびスマートフォンアプリの開発プロジェクトに参加し、既存機能の改修、仕様調査、不具合修正、QA業務などを担当しています。\n\n" +
      "主にAI帳票自動入力サービス、LLMによる商標調査を組み込んだオンライン商標登録サービス、スマートフォンアプリなどのプロジェクトに携わっています。\n\n" +
      "既存システムの仕様調査やコード分析、不具合の原因調査・修正、帳票へのデータ自動入力機能の調査・動作検証、顧客からの問い合わせに関する仕様調査・回答案の作成などを行っています。\n\n" +
      "また、仕様やユースケースに沿った動作検証、テストデータを用いた機能検証、不具合の再現確認・報告、修正後の再検証を行い、Claude CodeやCodexなどのAI開発支援ツールも活用しながら、サービスの品質向上に取り組んでいます。",
    tags: [
      "Git",
      "GitHub",
      "Claude Code",
      "Codex",
      "iOS",
      "TestFlight",
      "QA",
      "手動テスト",
    ],
    techsLabel: "使用技術・ツールなど",
    techs: "Git, GitHub, Claude Code, Codex, iOS, TestFlight, QA, 手動テスト",
    projectTechs:
      "React, Next.js, TypeScript, Supabase, Prisma, Stripe, Resend, LLM（Claude、OpenAI）",
    demo: "",
    github: "",
    images: ["/images/team.png"],
  },
  {
    type: "チーム開発",
    title: "Instagramチャットボットツール",
    mainImg: ["/images/team.png"],
    detail:
      "Nuxt 3（TypeScript）とLaravelを用いたチーム開発に参加し、既存システムに対する機能追加・UIの改善を担当しました。\n\n" +
      "主にInstagram連携のキャンペーン管理機能の改修、ダッシュボードのUI制作、バリデーションや表示ロジックの整理などを行いました。\n\n" +
      "Figmaで共有されたデザインをもとにUIを実装し、APIとの接続・非同期処理の調整も担当。チーム内ではGitでのブランチ管理や他メンバーのコード確認を通じて、実務に近い開発フローを学びました。",
    tags: [
      "Nuxt.js",
      "PHP",
      "Laravel",
      "Tailwind CSS",
      "TypeScript",
      "DynamoDB",
      "Docker",
      "GitHub",
    ],
    techs:
      "Nuxt.js, Laravel, PHP,Tailwind CSS, TypeScript, DynamoDB, Docker, GitHub",
    demo: "",
    github: "",
    images: ["/images/team.png"],
  },
  {
    type: "チーム開発",
    title: "マーケティング管理システム",
    mainImg: ["/images/team.png"],
    detail:
      "不動産会社向けのマーケティング管理システムのチーム開発に参加し、Laravelを用いたバックエンド開発を担当しました。\n\n" +
      "主に新しいデータ項目の追加、画面へのデータ出力処理、データベース設計の見直し、バリデーションの実装などを行いました。\n\n" +
      "フィルター条件の追加や絞り込み条件の改修も担当し、実務で求められる保守性と実用性を意識したコーディングに取り組みました。\n\n" +
      "Dockerで構築された開発環境でGitを用いてチーム連携し、他メンバーのコードやレビュー内容を参考にしながら開発を進めました。",
    tags: ["PHP", "Laravel", "MySQL", "Docker", "GitHub", "Mac環境"],
    techs: "PHP,Laravel, MySQL, Docker, GitHub",
    demo: "",
    github: "",
    images: ["/images/team.png"],
  },
];

const modalOpen = ref(false);
const modalIndex = ref(0);
const mainImage = ref("");
const navOpen = ref(false);

const openModal = (i) => {
  modalIndex.value = i;
  modalOpen.value = true;
  mainImage.value = getImagePath(works[i].images[0]);
  // console.log("画像パス:", mainImage.value);
};
const closeModal = () => {
  modalOpen.value = false;
};
const modalWork = computed(() => works[modalIndex.value]);

function tagClass(tag) {
  const colorMap = {
    "Nuxt.js": "bg-blue-100 text-blue-800",
    GAS: "bg-orange-100 text-orange-800",
    Firebase: "bg-yellow-100 text-yellow-800",
    GitHub: "bg-gray-100 text-gray-800",
    Laravel: "bg-red-100 text-red-800",
    MySQL: "bg-blue-100 text-blue-800",
    Docker: "bg-cyan-100 text-cyan-800",
    AWS: "bg-orange-100 text-orange-800",
    "Tailwind CSS": "bg-cyan-100 text-cyan-800",
    TypeScript: "bg-blue-100 text-blue-800",
    DynamoDB: "bg-yellow-100 text-yellow-800",
    JavaScript: "bg-gray-100 text-gray-700",
    PHP: "bg-purple-100 text-purple-800",
    "Vue.js": "bg-green-100 text-green-800",
    Vuetify: "bg-indigo-100 text-indigo-800",
    Git: "bg-orange-100 text-orange-800",
    Bitbucket: "bg-blue-100 text-blue-800",
    "Claude Code": "bg-orange-100 text-orange-800",
    Codex: "bg-gray-200 text-gray-900",
    iOS: "bg-sky-100 text-sky-800",
    TestFlight: "bg-sky-100 text-sky-800",
    QA: "bg-pink-100 text-pink-800",
    手動テスト: "bg-pink-100 text-pink-800",
    React: "bg-cyan-100 text-cyan-800",
    "Next.js": "bg-gray-200 text-gray-900",
    Supabase: "bg-emerald-100 text-emerald-800",
    Prisma: "bg-indigo-100 text-indigo-800",
    Stripe: "bg-violet-100 text-violet-800",
    Resend: "bg-gray-200 text-gray-900",
    "LLM（Claude、OpenAI）": "bg-amber-100 text-amber-800",
  };
  return `text-xs px-3 py-1 rounded-full font-medium ${
    colorMap[tag] || "bg-gray-100 text-gray-800"
  }`;
}
function getImagePath(path) {
  if (!path) return "";
  return (baseURL.endsWith("/") ? baseURL.slice(0, -1) : baseURL) + path;
}
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
