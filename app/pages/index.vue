<template>
<div class="max-w-[1200px] mx-auto h-screen">
    <div class="flex h-full w-full m-8 ">
        <GoogleSignInButton
        @success="handleLoginSuccess"
        @error="handleLoginError"
        ></GoogleSignInButton>
    </div>
 
</div>

</template>
<script setup lang="ts">
import { useFetch } from "#app";
import { GoogleSignInButton, type CredentialResponse,} from "vue3-google-signin";

// handle success event
const  handleLoginSuccess = async (response: CredentialResponse) => {
  const { credential } = response;
  console.log("Access Token", credential);
   try {
    // Make POST request to your NestJS backend
    const res = await useFetch("http://localhost:3000/google-authentication", {
      method: "POST",
      body: { token:credential },
    });
    
    console.log('Response:',res)

  } catch (err) {
    console.error("Request failed:", err);
  }

};

// handle an error event
const handleLoginError = () => {
  console.error("Login failed");
};
</script>

