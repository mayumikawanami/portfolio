<template>
  <section class="py-7 px-4">
    <div
      class="mx-auto w-full max-w-md sm:max-w-lg lg:max-w-xl bg-white p-6 sm:p-8 rounded-2xl shadow-md"
    >
      <form
        action="https://formspree.io/f/xovldjvj"
        method="POST"
        class="space-y-5"
      >
        <!-- 名前 -->
        <div>
          <label for="name" class="block text-sm font-medium text-gray-700">
            お名前
          </label>
          <input
            type="text"
            id="name"
            name="name"
            autocomplete="name"
            required
            class="mt-1 w-full border border-gray-300 rounded-lg p-3 shadow-sm focus:outline-none focus:ring-2 focus:ring-emerald-100"
          />
        </div>

        <!-- メールアドレス -->
        <div>
          <label for="email" class="block text-sm font-medium text-gray-700">
            メールアドレス
          </label>
          <input
            type="email"
            id="email"
            name="email"
            autocomplete="email"
            required
            class="mt-1 w-full border border-gray-300 rounded-lg p-3 shadow-sm focus:outline-none focus:ring-2 focus:ring-emerald-100"
          />
        </div>

        <!-- メッセージ -->
        <div>
          <label for="message" class="block text-sm font-medium text-gray-700">
            メッセージ
          </label>
          <textarea
            id="message"
            name="message"
            autocomplete="off"
            rows="5"
            required
            class="mt-1 w-full border border-gray-300 rounded-lg p-3 shadow-sm focus:outline-none focus:ring-2 focus:ring-emerald-100"
          ></textarea>
        </div>

        <!-- スパム防止 -->
        <input type="text" name="_gotcha" style="display: none" />

        <!-- サンクスページ遷移 -->
        <input
          type="hidden"
          name="_next"
          value="https://mayumi-k.main.jp/portfolio/thanks-page"
        />

        <!-- 送信ボタン -->
        <button
          type="submit"
          style="background-color: rgb(121, 198, 182)"
          class="w-full bg-emerald-500 text-white py-3 rounded-lg font-medium hover:opacity-90 transition"
        >
          送信する
        </button>
      </form>
    </div>
  </section>
</template>
