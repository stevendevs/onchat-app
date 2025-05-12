npm install -D @tailwindcss/forms




  <%= link_to "Edit this server", edit_server_path(@server), class: "w-full sm:w-auto text-center rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
  <%= link_to "Back to servers", servers_path, class: "w-full sm:w-auto text-center mt-2 sm:mt-0 sm:ml-2 rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
  <%= button_to "Destroy this server", @server, method: :delete, form_class: "sm:inline-block mt-2 sm:mt-0 sm:ml-2", class: "w-full rounded-md px-3.5 py-2.5 text-white bg-red-600 hover:bg-red-500 font-medium cursor-pointer", data: { turbo_confirm: "Are you sure?" } %>

















  <% content_for :title, "Showing channel" %>

<%= turbo_frame_tag :dashboard do %>
  <div class="max-w-2xl mx-auto p-4 h-screen flex flex-col">

  <!-- Chat Messages Area -->
  <div class="flex-1 overflow-y-auto py-4 space-y-4">
    <!-- Received Message -->
    <div class="flex items-start">
      <div class="bg-white rounded-lg p-3 shadow-sm max-w-xs sm:max-w-md">
        <p class="text-gray-800">Hola, ¿cómo estás hoy?</p>
        <span class="text-xs text-gray-500 mt-1 block">10:23 AM</span>
      </div>
    </div>
    
    <!-- Sent Message -->
    <div class="flex items-start justify-end">
      <div class="bg-blue-500 rounded-lg p-3 shadow-sm max-w-xs sm:max-w-md">
        <p class="text-white">Muy bien, gracias. ¿Y tú?</p>
        <span class="text-xs text-blue-200 mt-1 block">10:24 AM</span>
      </div>
    </div>
    
    <!-- Received Message -->
    <div class="flex items-start">
      <div class="bg-white rounded-lg p-3 shadow-sm max-w-xs sm:max-w-md">
        <p class="text-gray-800">Todo bien. ¿Qué te parece este diseño minimalista?</p>
        <span class="text-xs text-gray-500 mt-1 block">10:26 AM</span>
      </div>
    </div>
    
    <!-- Sent Message -->
    <div class="flex items-start justify-end">
      <div class="bg-blue-500 rounded-lg p-3 shadow-sm max-w-xs sm:max-w-md">
        <p class="text-white">Me encanta la simplicidad. Es muy elegante y funcional.</p>
        <span class="text-xs text-blue-200 mt-1 block">10:27 AM</span>
      </div>
    </div>
  </div>
  
  <!-- Message Input Area -->
  <div class="border-t border-gray-200 pt-4">
    <div class="flex space-x-2">
      <textarea 
        class="flex-1 resize-none border border-gray-300 rounded-lg p-3 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
        placeholder="Escribe un mensaje..."
        rows="2"
      ></textarea>
      <button class="bg-blue-500 hover:bg-blue-600 text-white font-medium rounded-lg px-4 py-2 self-end transition-colors duration-200">
        Enviar
      </button>
    </div>
  </div>
</div>
<% end %>







 <% @server_channel.messages.order(created_at: :asc).each do |message| %>
          <% if message.user == current_user %>
            <!-- Sent message -->
            <div class="flex justify-end">
              <div class="bg-blue-500 text-white p-3 rounded-lg shadow max-w-xs sm:max-w-md">
                <p><%= message.body %></p>
                <span class="text-xs text-blue-200 mt-1 block"><%= message.created_at.strftime("%H:%M") %></span>
                 <span class="text-xs text-blue-200 mt-1 block"> by <%= message.user.username %></span>

              </div>
            </div>
          <% else %>
            <!-- Received message -->
            <div class="flex">
              <div class="bg-gray-100 text-gray-800 p-3 rounded-lg shadow max-w-xs sm:max-w-md">
                <p><%= message.body %></p>
                <span class="text-xs text-gray-500 mt-1 block"><%= message.created_at.strftime("%H:%M") %></span>
              </div>
            </div>
          <% end %>










          <%= form_with url: server_channel_messages_path(@server, @server_channel), scope: :message, local: true do |f| %>
    <div class="flex space-x-2">
      <%= f.text_area :body,
        rows: 1,
        class: "flex-1 resize-none border border-gray-300 rounded-lg p-3 focus:outline-none focus:ring-2 focus:ring-blue-500",
        placeholder: "Escribe un mensaje..." %>

      <%= f.submit "Enviar", class: "bg-blue-500 hover:bg-blue-600 text-white font-medium rounded-lg px-4 py-2 transition-colors duration-200" %>
    </div>
  <% end %>




  <body class="flex">
  <!-- Sidebar básico -->
  <div class="w-64 h-screen bg-gray-800 text-white">
    <!-- Logo o título -->
    <div class="p-4 border-b border-gray-700">
      <h2 class="text-xl font-bold">Mi App</h2>
    </div>
    
    <!-- Elementos de navegación -->
    <div class="p-4">
      <div class="py-2 px-4 rounded hover:bg-gray-700 cursor-pointer">Inicio</div>
      <div class="py-2 px-4 rounded hover:bg-gray-700 cursor-pointer mt-2">Perfil</div>
      <div class="py-2 px-4 rounded hover:bg-gray-700 cursor-pointer mt-2">Mensajes</div>
      <div class="py-2 px-4 rounded hover:bg-gray-700 cursor-pointer mt-2">Configuración</div>
    </div>
  </div>
  
  <!-- Contenido principal -->
  <div class="flex-1 p-10 bg-gray-100">
    <h1 class="text-2xl font-bold">Contenido Principal</h1>
    <p class="mt-4">Este es un ejemplo de un sidebar muy simple con Tailwind CSS.</p>
  </div>
</body>



  <h2 class="text-xl font-bold">Mi App</h2>





    
  <div class="flex items-center bg-gray-100 rounded-md px-4 py-2">
    <span class="text-sm text-gray-700 truncate">https://tuapp.com/invite?code=XYZ123</span>
    <button class="ml-auto text-blue-600 hover:text-blue-800 text-sm font-medium">Copiar</button>
  </div>



  
    <% if @server.owner == current_user %>

    <div class="flex w-full justify-center items-center bg-gray-100 rounded-md px-4 py-2">
  
  
    <%= link_to "Create Invite Link", server_invite_links_path(@server), 
    class: "focus:outline-none text-white bg-yellow-400 hover:bg-yellow-500 focus:ring-4 focus:ring-yellow-300 font-medium rounded-lg text-sm px-5 py-2.5  dark:focus:ring-yellow-900",
      data: { turbo_method: :post} %>
  
    </div>
    <% end %>


    devise turbo 